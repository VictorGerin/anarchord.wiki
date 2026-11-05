# Laboratório de testes distribuídos

[← Home](Home) · Código: [`lab/`](https://github.com/VictorGerin/anarchord/tree/main/lab), [`anarchord-agent`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-agent/src/main.rs), [`Dockerfile`](https://github.com/VictorGerin/anarchord/blob/main/Dockerfile)

"Testes unitários distribuídos": cada cenário sobe vários nós Anarchord em contêineres, **cada um atrás do seu próprio roteador NAT de verdade**, e um orquestrador central em Python manda comandos, sincroniza os nós e valida os resultados.

```bash
python lab/run.py                 # compila e roda todos os cenários
python lab/run.py hole file       # só cenários cujo nome contém "hole" ou "file"
python lab/run.py --keep-images   # não apaga as imagens no fim
python lab/run.py --no-build      # usa a imagem de um --keep-images anterior
python lab/run.py --keep          # mantém os contêineres do cenário que falhar, para investigar
python lab/run.py --list          # lista os cenários
```

Requisitos: Docker (com Compose) e Python 3.9+. Nada mais: o tracker, o relay e o bootstrap rodam dentro do laboratório.

**Limpeza:** no fim, o `run.py` remove os contêineres e as redes dos cenários e também as imagens do laboratório (`anarchord-lab`, `anarchord-toolchain` e versões antigas sem nome, marcadas com o label `anarchord.lab=1`). Os artefatos do cargo ficam em `target/lab-linux`, então a próxima execução só remonta as imagens, sem recompilar as dependências. Ficam o cache de build do Docker e o volume `anarchord-cargo-registry` (crates baixados); para apagá-los: `docker builder prune` e `docker volume rm anarchord-cargo-registry`.

## Topologia

```
                    ┌──────────── orquestrador (lab/run.py, no host) ──────────┐
                    │  cenários: manda comandos, espera eventos, valida        │
                    └───┬──────────────┬──────────────┬────────────────────────┘
                 docker exec -i   docker exec -i  docker exec -i     (stdin/stdout: fora da rede testada)
                        │              │              │
   ┌────────── WAN do laboratório 172.31.77.0/24 (sem internet) ─────────────────┐
   │   relay / raiz da DHT (.10)     tracker BitTorrent (.5)     nós públicos     │
   │         │                          │                                         │
   │   [roteador NAT a] (.101)     [roteador NAT b] (.102)    ...                 │
   └─────────┼──────────────────────────┼─────────────────────────────────────────┘
       LAN a 10.77.1.0/24          LAN b 10.77.2.0/24
         alice (.10)                  bob (.10)
```

Cada cenário gera o seu `compose.json` em `lab/results/<cenário>/` e sobe só o que declarou:

| Contêiner | `ROLE` | O que faz |
|---|---|---|
| Roteador NAT | `router` | Duas interfaces (LAN e WAN), `iptables MASQUERADE`. `cone`: mapeamento independente do destino. `symmetric`: `--random-fully`, porta nova a cada destino |
| Nó atrás de NAT | `peer` | A rota padrão passa a ser o roteador da LAN |
| Nó público | `public` | Direto na WAN: relay, raiz da DHT ou um par sem NAT |
| Tracker | `tracker` | Tracker BitTorrent UDP ([BEP 15](https://www.bittorrent.org/beps/bep_0015.html)) mínimo em Python ([`lab/tracker.py`](https://github.com/VictorGerin/anarchord/blob/main/lab/tracker.py)) |

O roteador se comporta como um roteador doméstico:
- deixa passar o que sai da LAN;
- da WAN para a LAN, só aceita o que for resposta a uma conexão existente;
- descarta pacotes não solicitados vindos da WAN, também os endereçados a ele mesmo.

Esse último ponto importa para o hole punching. Se o roteador aceitasse a sonda do outro lado, o conntrack a registraria como conexão local, e o `MASQUERADE` trocaria a porta do mapeamento. O NAT viraria simétrico na prática.

`NETEM` aplica `tc netem` na interface do nó (ex.: `delay 60ms 20ms loss 3%`, `rate 8mbit`). Ele age na **saída**, então o limite de banda vai em quem envia os dados.

### Isolamento garantido

- **WAN:** é uma rede `internal` do Docker.
- **LANs:** não podem ser `internal`, porque o Docker descartaria os pacotes para fora da sub-rede antes de chegarem ao roteador. O isolamento vem das rotas: o roteador não tem rota padrão, e os nós saem só pelo roteador.
- **Checagem automática:** antes de cada cenário, `Lab.check_isolated()` faz um ping em `1.1.1.1` de cada contêiner. Se algum alcançar a internet, o cenário falha.
- **Nada de serviços públicos:** os nós rodam com `--isolated --no-mdns`. Não conhecem os bootstraps do IPFS nem os trackers públicos embutidos, e não usam mDNS. Se os pares se acham, foi pelo mecanismo que o cenário está testando. Se os serviços públicos mudarem ou caírem, nenhum teste é afetado.

## O agente: um nó controlado por JSON

Cada nó roda o [`anarchord-agent`](CLI-e-TUI#anarchord-agent-nó-sem-interface), um binário à parte que usa o core como biblioteca, igual à TUI:

- **stdin**: um `CoreCommand` em JSON por linha, por exemplo `{"JoinChannel":"geral"}`, `{"Server":{"Create":"Guilda"}}` ou `"ListPeers"`;
- **stdout**: um `CoreEvent` em JSON por linha, na ordem em que o core emitiu;
- **stderr**: logs (`RUST_LOG`).

O orquestrador inicia o agente com `docker exec -i`. O controle passa pelo stdin/stdout, **fora da rede que está sendo testada**: uma rede de gerenciamento deixaria os nós se falarem por fora do NAT.

## Escrevendo um cenário

Os cenários ficam em [`lab/scenarios.py`](https://github.com/VictorGerin/anarchord/blob/main/lab/scenarios.py):

```python
@scenario("Enxame: quem baixou distribui depois que o publicador sai")
async def file_swarm(lab):
    alice, bob, carol = (lab.peer(n, lab.nat(n)) for n in ("alice", "bob", "carol"))
    lab.relay()                                  # declara o relay
    await lab.up()                               # sobe contêineres, confere isolamento
    relay = await lab.start_relay()
    for node in (alice, bob, carol):
        await node.start(*relay.bootstrap_args)  # --bootstrap <relay TCP> --bootstrap <relay QUIC>
    await lab.connect(bob, alice)                # pelo relay; espera os dois se identificarem
    await lab.join_room("arquivos", alice, bob, carol)   # barreira: todos se veem na sala

    digest = await alice.make_file("/data/filme.bin", 6 * MB)   # arquivo aleatório + SHA-256
    alice.send({"ShareFile": "/data/filme.bin"})
    offer = await bob.wait("File.Offered", where=lambda o: o["name"] == "filme.bin")
    bob.send({"GetFile": offer["cid"][8:16]})
    await bob.wait("File.Completed", timeout=180)
    await alice.kill()                           # queda, sem aviso
    carol.send({"GetFile": offer["cid"][8:16]})
    await carol.wait("File.Completed", timeout=180)
    await lab.same_file({bob: ..., carol: ...}, digest)
```

| API | O que faz |
|---|---|
| `lab.nat(nome, "cone" \| "symmetric")` | Declara uma LAN com roteador NAT |
| `lab.peer(nome, nat, netem=None)` · `lab.public(nome)` | Declara um nó atrás do NAT · na WAN |
| `lab.relay()` · `lab.root()` · `lab.tracker()` | Declara o relay, o nó raiz da DHT ou o tracker (este devolve `host:porta`) |
| `await lab.up()` | Gera o compose, sobe tudo, espera a rede ficar pronta e confere o isolamento |
| `relay = await lab.start_relay()` · `root = await lab.start_root()` | Inicia o relay (`--relay-server`) ou o nó raiz da DHT e devolve o nó |
| `node.bootstrap_args` | `["--bootstrap", <TCP>, "--bootstrap", <QUIC>]` desse nó, para passar a outro no `start` |
| `await node.start(*flags)` | Inicia o agente com os argumentos fixos (`BASE_ARGS`: `--lab --isolated --no-mdns --port 4001`) mais as flags do cenário |
| `node.send(comando)` · `node.server(comando)` | Manda um `CoreCommand` · um `ServerCommand` |
| `await node.wait("File.Completed", where=..., timeout=..., since=...)` | Espera um evento; falha com `StepFailed` se não vier |
| `node.mark()` · `since=` | Considera só eventos depois de um ponto |

**Argumentos sempre explícitos.** Fora os fixos de `BASE_ARGS`, tudo o que um nó recebe está no `start` do cenário, inclusive como ele acha os outros:

| No cenário | Descoberta |
|---|---|
| `start(*relay.bootstrap_args)` | DHT, com o relay como bootstrap |
| `start(*root.bootstrap_args)` | DHT, com o nó raiz como bootstrap |
| `start("--tracker", tracker)` | Só o tracker do laboratório |
| `start("--no-discovery", "--connect", alice.address)` | Só discagem direta |
| `start()` | Nada: o nó fica sozinho |

O comando completo de cada nó aparece no `events.log` do cenário, na linha `▶ anarchord-agent ...`.
| `await node.expect_none(...)` | Garante que um evento **não** chegou |
| `await node.kill()` · `await node.stop()` | Queda (`kill -9`) · encerramento normal |
| `await node.sh(cmd)` · `make_file` · `sha256` | Comandos no contêiner |
| `await lab.connect(a, b)` | `a` conecta em `b` pelo endereço de circuito no relay |
| `await lab.join_room(sala, *nós)` | Barreira: todos entram e cada um vê todos |
| `lab.step(texto)` | Marca o passo no terminal e no log |

Os eventos chegam no formato padrão do serde: `{"File": {"Completed": {...}}}`. O caminho `"File.Completed"` devolve o conteúdo interno; variantes sem dados (`"Stopped"`) devolvem `True`.

## Resultados e investigação

```
▶ [1/12] Hole punching entre dois NATs cone  (hole_punching_cone)
      · os dois detectam o NAT e reservam um endereço no relay
      · Bob conecta em Alice pelo relay
      · DCUtR promove a conexão para direta
      · chat funciona pela conexão
   ✅ 47.3 s
...
13/13 cenários passaram
```

- Cada passo que não acontece no tempo vira `StepFailed`, com o nó e o que se esperava.
- `lab/results/<cenário>/events.log` tem tudo de todos os nós, em ordem de tempo: comandos enviados (`→`), eventos recebidos (`←`), stderr (`!`) e passos (`■`).
- `LAB_RUST_LOG=warn,libp2p_dcutr=debug python lab/run.py hole` liga logs do libp2p nos agentes.
- `--keep` deixa os contêineres de pé (`docker exec -it anarlab_<cenário>_<nó> sh`).

## Cenários

| Cenário | Valida |
|---|---|
| `hole_punching_cone` | AutoNAT detecta o NAT, reserva no relay, conexão pelo circuito e **DCUtR promove para conexão direta** (QUIC); chat pela conexão |
| `symmetric_nat_relay` | Atrás de NAT simétrico não há hole punching; chat e **arquivo de 2 MB passam pelo relay** |
| `chat_three_lans` | 3 nós em 3 LANs; cada um fala e todos recebem de todos, com o autor certo |
| `file_swarm` | Enxame de 6 MB; o publicador cai e o terceiro baixa de quem já tinha baixado |
| `resume_download` | Download de 24 MB interrompido (`kill -9`) retoma depois de reiniciar o nó, de onde parou |
| `server_lifecycle` | Servidor entre NATs: convite, configuração, chave do grupo MLS, chat cifrado, níveis de moderação, ban que tira do grupo e corta o acesso |
| `voice_and_screen` | Voz sintética ouvida pelo outro; tela anunciada, assistida, 120+ quadros 640×360 recebidos |
| `lossy_network` | Perda de 3% e latência de 40–60 ms: chat completo e arquivo de 3 MB íntegro |
| `connect_direct` | `--connect` entre dois nós públicos |
| `connect_from_behind_nat` | `--connect` de dentro de um NAT para um nó público, e chat pela conexão de saída |
| `tracker_bootstrap` | Descoberta **só pelo tracker** do laboratório (sem DHT, sem mDNS) |
| `dht_root_bootstrap` | Descoberta **só pela DHT** de um nó raiz (sem tracker, sem mDNS) |
| `peer_exchange` | **Troca de pares**: Bob e Carol, atrás de NATs diferentes, só conhecem Alice (relay público, sem DHT nem tracker). Alice indica o circuito de cada um ao outro, eles conectam e o DCUtR faz o hole punching |
| `dm_mailbox_and_sniffer` | **DMs 1:1 E2EE, Mailbox Offline e Sniffer**: DM online com chaves efêmeras, DM offline entregue por guardião amigo com deduplicação após reinício e validação criptográfica dos pacotes brutos (`packets.jsonl`) |
| `dm_asymmetric_firewall` | **Firewall Assimétrico de DMs**: limites distintos para amigos vs desconhecidos, bloqueio progressivo (`1m → 5m → 30m → 24h`), aviso único de cortesia E2EE e `/firewall unblock` |

A bateria completa leva cerca de 10 minutos, mais a compilação.

## Compilação

`lab/run.py` não compila dentro do `docker build`. Ele roda o cargo num contêiner com o projeto montado e guarda os artefatos em **`target/lab-linux/`**. O `target/` normal é do sistema do host (no Windows, MSVC) e não serve para Linux. Na próxima execução, o cargo recompila só os crates do projeto que mudaram, e a imagem final só copia os binários.

- O toolchain é `rust:1-bookworm`, a mesma distribuição da imagem de runtime, para a glibc do build e da execução baterem.
- `--target-volume`: guarda os artefatos num volume do Docker em vez de `target/lab-linux`. É mais rápido no Windows e no macOS, onde montar pastas do host é lento.
- `docker build .` sem argumentos continua compilando tudo dentro da imagem, para quem só quer a imagem.

## O que o laboratório já encontrou

| Problema | Correção |
|---|---|
| O relay do libp2p limita cada circuito a **128 KB e 2 minutos** por padrão: um arquivo pelo relay nunca terminava | Nosso relay usa 1 GB e 1 hora por circuito |
| Do lado de quem recebe, uma conexão relayada aparece só como `/p2p/<id>` e era marcada como direta | `ConnectedPoint::is_relayed()` |
| Hole punching por TCP é impossível sem reuso de porta: a conexão de saída usa porta efêmera | O bootstrap inclui o endereço QUIC: a conexão QUIC usa a porta de escuta, e o endereço observado serve ao DCUtR |
| **Download retomado nunca encontrava pares**: o nó voltava em outro canal e não recebia mais os `Have` da sala do arquivo (o mesmo acontecia ao trocar de canal no meio de um download) | O nó continua inscrito na sala de cada download em andamento |
| Se um nó cai e volta antes de a conexão antiga expirar, o gossipsub do outro lado não reenvia as inscrições na conexão nova | Limitação do libp2p, registrada em [Limitações](Limitacoes-e-Roadmap) |

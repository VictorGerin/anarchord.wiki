# Descoberta de pares e NAT

[← Home](Home) · Código: [`node.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/node.rs), [`tracker.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/tracker.rs), [`relay.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/relay.rs), [`bootstrap.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/bootstrap.rs)

Sem servidor central, um nó precisa descobrir sozinho onde estão os outros. O Anarchord usa quatro mecanismos ao mesmo tempo:

| Mecanismo | Alcance | Configuração |
|---|---|---|
| [mDNS](#mdns) | Rede local | Ligado por padrão (`mdns`) |
| [DHT Kademlia](#dht-amino-do-ipfs) | Internet | Bootstrap: nós do IPFS embutidos e/ou `bootstrap` informados |
| [Trackers BitTorrent](#trackers-bittorrent-bep-15) | Internet | Trackers públicos embutidos e/ou `trackers` informados |
| `--connect <multiaddr>` | Endereço específico | Sempre |

### Bootstrap configurável e redes isoladas

As listas públicas embutidas (nós de bootstrap do IPFS em `bootstrap.rs` e trackers em `OPENTRACKER_SERVERS`) podem sair do ar ou mudar a qualquer momento. Por isso o core aceita listas próprias:

| `CoreConfig` | `anarchord-agent` | Efeito |
|---|---|---|
| `bootstrap` | `--bootstrap <multiaddr>` (repetível) | Nós de bootstrap da DHT (com `/p2p/<id>`) |
| `trackers` | `--tracker <host:porta>` (repetível) | Trackers UDP |
| `public_defaults` | `--isolated` desliga | Usa também as listas públicas embutidas |
| `mdns` | `--no-mdns` desliga | Descoberta na rede local |

- **CLI:** usa as listas públicas, como antes.
- **[Laboratório](Laboratorio-de-Testes):** roda tudo isolado, com o próprio nó raiz de DHT e o próprio tracker. Tem cenários que provam cada caminho sozinho: só tracker, só DHT, só `--connect`.

Todos os mecanismos usam o mesmo namespace, `global-anarchord-discovery` (`DHT_DISCOVERY_NAMESPACE`). Nós com namespaces diferentes não se encontram pela internet.

```mermaid
flowchart LR
    N["Novo nó"] -->|multicast| MDNS["mDNS<br/>(LAN)"]
    N -->|provider record| DHT["DHT Amino<br/>(IPFS)"]
    N -->|announce BEP 15| TRK["Trackers<br/>BitTorrent"]
    MDNS --> P["Outros nós Anarchord"]
    DHT --> P
    TRK --> P
```

## mDNS

Ligado por padrão. Anuncia e descobre nós na mesma rede local (inclusive na mesma máquina). Ao receber `mdns::Event::Discovered`, o core disca o par se ainda não estiver conectado. É o caminho mais rápido: em testes locais os nós se conectam em poucos segundos.

## DHT Amino do IPFS

O nó entra na DHT pública do IPFS (a "Amino") e a usa como uma lista telefônica distribuída.

1. **Bootstrap** (`P2PNode::bootstrap_dht`): registra no Kademlia os nós de bootstrap de `bootstrap.rs` (endereços `/dnsaddr/bootstrap.libp2p.io/...` e um IP fixo) e chama `bootstrap()`. O Kademlia também refaz o bootstrap periodicamente sozinho.
2. **Tabela de roteamento**: quando o Identify de um par informa que ele fala `/ipfs/kad/1.0.0`, os endereços dele entram na tabela.
3. **Anúncio** (`dht_start_providing`): o nó publica um *provider record* para a chave de descoberta. Isso acontece sempre que um **endereço externo é confirmado** (pelo AutoNAT ou por uma reserva de relay aceita), porque o registro carrega os endereços externos do nó. Sem endereço externo, o registro seria inútil.
4. **Busca** (`dht_find_peers`): a cada **30 s**, o nó pede os provedores da chave. Cada provedor encontrado (exceto ele mesmo) é discado pelo PeerId. Os endereços do provedor ficam disponíveis ao Kademlia enquanto a consulta está ativa.

### A chave de descoberta

```rust
dht_discovery_key() = [0x12, 0x20] ++ SHA-256("global-anarchord-discovery")
```

É um **multihash SHA2-256**, o mesmo formato de um CIDv0 do IPFS, para os nós da Amino aceitarem o registro.

### Efeitos colaterais

Com a DHT ativa, o nó se conecta a **centenas de nós do IPFS** (667 em 90 s numa medição). Por isso:
- conexões e desconexões genéricas vão para o log de debug, não para a TUI;
- o comando `/peers` mostra os pares Anarchord separados do total de conexões.

## Trackers BitTorrent (BEP 15)

Uma tarefa em segundo plano anuncia o nó nos trackers UDP configurados (os públicos de `OPENTRACKER_SERVERS` e/ou os informados), usando o protocolo [BEP 15](https://www.bittorrent.org/beps/bep_0015.html):

1. **Connect**: handshake com a constante mágica `0x41727101980`, recebe um `connection_id`.
2. **Announce**: envia o `info_hash` (20 bytes) com a porta do nó e recebe a lista de pares (6 bytes cada: IPv4 + porta).

- `info_hash = SHA-256("ANARCHORD_P2P_TRACKER_BOOTSTRAP_V1:" + namespace)[..20]`
- O "peer_id" do BitTorrent são os primeiros 20 bytes do PeerId do libp2p.
- Repete a cada **10 s**, parando no primeiro tracker que responde.
- Cada par retornado é discado em TCP **e** QUIC na porta anunciada (que serve aos dois graças à [porta compartilhada](Rede#porta-compartilhada-tcpquic)).
- Ao encerrar (Ctrl+C ou `/quit`), envia `event = stopped` para sair da lista.

O tracker devolve também o próprio nó (pelo IP público). Essa conexão falha e é ignorada.

## NAT: AutoNAT, relay e hole punching

A maioria dos usuários está atrás de um roteador (NAT) e não pode receber conexões de fora. O Anarchord resolve isso em três etapas:

```mermaid
sequenceDiagram
    participant A as Alice (atrás de NAT)
    participant R as Relay público
    participant B as Bob
    A->>A: AutoNAT conclui: Private
    A->>R: reserva em /p2p/R/p2p-circuit
    R-->>A: ReservationReqAccepted
    Note over A: endereço externo confirmado:<br/>/ip4/R/.../p2p/R/p2p-circuit/p2p/A<br/>→ anuncia na DHT
    B->>R: conecta em Alice via relay
    R-->>A: conexão relayada
    A-->B: DCUtR: tentam conexão direta simultânea (hole punching)
    Note over A,B: sucesso → conexão direta; falha → seguem pelo relay
```

1. **AutoNAT** pede a outros nós que tentem se conectar de volta. Se ninguém consegue, o status vira `Private`.
2. **RelayManager** (`relay.rs`) escolhe relays:
   - candidatos são pares cujo Identify anuncia o protocolo HOP do Circuit Relay v2 e têm endereço **público** direto em TCP ou QUIC (IPs privados, CGNAT `100.64/10`, loopback, WebSocket e WebTransport são descartados);
   - mantém até **2 reservas** (`MAX_RELAY_RESERVATIONS`);
   - se uma reserva cai, o relay vai para a lista de falhas e outro é tentado.
3. **DCUtR**: quando alguém conecta via relay, os dois lados tentam abrir uma conexão direta ao mesmo tempo. O resultado vira evento: `NetworkEvent::HolePunched` ou `HolePunchFailed` (e a conexão segue pelo relay).

### Por que o hole punching acontece por QUIC

O DCUtR usa o endereço público **observado** de cada nó (o IP e a porta que o NAT mostra para fora).
- **TCP:** a conexão de saída usa uma porta efêmera, diferente da porta de escuta, então o endereço observado não serve para entrar.
- **QUIC:** o mesmo socket UDP escuta e disca, e a porta se mantém no NAT.

Por isso o nó deve falar QUIC com o relay. No laboratório, o bootstrap inclui o endereço QUIC do relay.

### Validado no laboratório

No [laboratório](Laboratorio-de-Testes), com roteadores NAT reais (iptables):
- **NAT cone:** o AutoNAT detecta o NAT, os dois nós reservam no relay, conectam pelo circuito e o **DCUtR promove para conexão direta**.
- **NAT simétrico:** não há conexão direta, e chat e arquivos passam pelo relay.

Na internet, atrás de NAT doméstico, as reservas em relays públicos da rede IPFS também foram confirmadas. Falta validar o hole punching entre duas redes domésticas reais diferentes.

### Servidor de relay

Um nó público pode atender como relay (`relay_server`, `--relay-server` no agente). Os circuitos aceitam até **1 GB e 1 hora**. O padrão do libp2p, 128 KB e 2 minutos, só serve para sinalização: um arquivo pelo relay nunca terminava, e foi o laboratório que mostrou isso.

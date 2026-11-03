# Primeiros passos

[← Home](Home)

## Pré-requisitos

- Rust estável (`rustup`)
- Para compilar dependências nativas (Opus, OpenH264): um compilador C/C++. No Windows, as Build Tools do Visual Studio. No Linux, `cmake`, `nasm`, `clang` e as bibliotecas de desenvolvimento de ALSA/XCB/PipeWire (a lista exata está no [`Dockerfile`](https://github.com/VictorGerin/anarchord/blob/main/Dockerfile)).

## Compilar

```bash
cargo build --release -p p2p-cli
```

O binário fica em `target/release/p2p-cli` (`p2p-cli.exe` no Windows). A primeira compilação leva alguns minutos por causa das dependências nativas.

## Rodar um nó

```bash
cargo run --release -p p2p-cli -- --nick SeuNick
```

Na primeira execução é criado o arquivo `identity.json` no diretório atual, com a sua chave privada. Guarde esse arquivo: ele **é** a sua identidade. Ver [Identidade](Identidade).

Sem argumentos de rede, o nó:
1. escolhe uma porta livre e escuta nela em TCP e QUIC;
2. entra na DHT Amino do IPFS e procura outros nós Anarchord;
3. se anuncia nos trackers BitTorrent públicos;
4. procura pares na rede local por mDNS.

## Dois nós na mesma máquina

Cada nó precisa da própria identidade:

```bash
# terminal 1
p2p-cli --nick Alice --identity-file alice.json
# terminal 2
p2p-cli --nick Bob --identity-file bob.json
```

Eles se encontram sozinhos por mDNS em poucos segundos e aparecem em "Membros #geral" um para o outro.

## Conectar direto a um endereço conhecido

```bash
p2p-cli --nick Bob --connect /ip4/192.168.0.10/tcp/40000
```

O endereço é um [multiaddr](https://docs.libp2p.io/concepts/fundamentals/addressing/). O nó mostra os endereços em que está escutando na aba ⚙️ Sistema da TUI.

## Rede isolada (sem internet)

```bash
p2p-cli --nick Alice --no-auto-bootstrap
```

Desliga a DHT e os trackers. A descoberta fica só por mDNS e `--connect`. Para uma rede própria com bootstrap e tracker seus, use o `anarchord-agent` com `--isolated --bootstrap ... --tracker ...` (é o que o [laboratório](Laboratorio-de-Testes) faz).

## Bots e servidores: anarchord-agent

```bash
anarchord-agent --nick Radio --data-dir radio --auto-voice geral --synth-audio --synth-video
```

Nó sem interface, controlado por JSON no stdin/stdout: entra na sala de voz `geral` tocando uma melodia e transmite vídeo sintético. Ver [anarchord-agent](CLI-e-TUI#anarchord-agent-nó-sem-interface).

## Testes de ponta a ponta

```bash
cargo test --workspace --lib --bins --test two_nodes --test runtime
python lab/run.py        # nós em contêineres atrás de NATs reais (precisa de Docker)
```

Próximos passos: [CLI e TUI](CLI-e-TUI) para os comandos, ou [Arquitetura](Arquitetura) para entender o código.

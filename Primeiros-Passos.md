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

O endereço é um [multiaddr](https://docs.libp2p.io/concepts/fundamentals/addressing/). O nó imprime os endereços em que está escutando ao iniciar (em modo `--daemon`) ou na barra de log da TUI.

## Rede isolada (sem internet)

```bash
p2p-cli --nick Alice --no-auto-bootstrap
```

Desliga a DHT e os trackers. A descoberta fica só por mDNS e `--connect`. É o modo usado nos testes Docker.

## Modo daemon (bots e servidores)

```bash
p2p-cli --daemon --nick Radio --auto-voice geral --synth-audio --synth-video
```

Sem TUI: imprime os eventos no stdout, aceita arquivos automaticamente e, com as flags acima, entra na sala de voz `geral` tocando uma melodia e transmite vídeo sintético. Ver [CLI e TUI](CLI-e-TUI#modo-daemon).

Próximos passos: [CLI e TUI](CLI-e-TUI) para os comandos, ou [Arquitetura](Arquitetura) para entender o código.

# Arquitetura

[← Home](Home)

## Visão geral

```mermaid
flowchart TB
    subgraph IFACE["Interfaces (usam o core como biblioteca)"]
        CLI["p2p-cli<br/>TUI Ratatui + janela de vídeo"]
        AGENT["p2p-agent<br/>anarchord-agent: JSON no stdin/stdout"]
        GUI["GUI futura (Tauri), mobile"]
    end
    subgraph CORE["p2p-core (toda a lógica, multiplataforma)"]
        RT["runtime/<br/>loop de eventos: rede · chat · dm · voz · tela · servidores · arquivos"]
        WIRE["wire.rs<br/>motor de protocolo versionado (v1..=v2), capacidades e assinaturas"]
        NODE["node.rs<br/>Swarm libp2p + Identify estendido"]
        COMM["community/<br/>cadeia · certificados · MLS"]
        DM["dm.rs<br/>DM E2EE 1:1 · Mailbox Guardiões · Firewall"]
        FILES["files/<br/>enxame de arquivos (/anarchord/files/2 e /1)"]
        SCREEN["screen/"]
        VOICE["voice.rs"]
        ID["identity.rs"]
        SNIFF["sniffer.rs<br/>dissecador bruto de pacotes"]
    end
    CLI <-->|CoreCommand / CoreEvent| RT
    AGENT <-->|CoreCommand / CoreEvent| RT
    GUI -.-> RT
    RT --> NODE
    RT --> WIRE
    RT --> COMM
    RT --> DM
    RT --> FILES
    RT --> SCREEN
    RT --> VOICE
    RT --> SNIFF
    NODE --> ID
```

O princípio do projeto é **toda a lógica no `p2p-core`**. As interfaces só traduzem: o usuário (ou um programa) vira `CoreCommand`, e os `CoreEvent` viram tela ou texto. Uma GUI ou um app mobile usam o mesmo core sem reimplementar nada.

## A API do core

```rust
let (core, task) = Core::start(CoreConfig { identity, port, servers_dir, download_dir, ... })?;
let (commands, mut events) = core.split();
tokio::spawn(minha_interface(commands, events));   // manda comandos, recebe eventos
task.run().await;                                    // o loop do nó
```

- **`CoreCommand`** ([`runtime/command.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/runtime/command.rs)): tudo o que uma interface pode pedir. Exemplos: `SendMessage`, `JoinChannel`, `JoinVoice`, `ToggleMute`, `StartScreenShare`, `WatchScreen`, `ShareFile`, `GetFile`, `Dial`, `AddFriend`, `OpenDm`, `SendDm`, `ShowConfig`, `SetConfig`, `ListFirewall`, `UnblockPeer`, `Server(ServerCommand)`, `Shutdown`.
- **`CoreEvent`** ([`runtime/event.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/runtime/event.rs)): tudo o que acontece, em enums tipados.
  - Cada área tem o seu enum: `NetworkEvent`, `VoiceEvent`, `ScreenEvent`, `FileEvent`, `ServerNotice` e `ServerChange`.
  - Os erros são `CoreError`.
  - O estado vem em eventos próprios: `SpaceChanged`, `ChannelMembers`, `ChatMessage`, `DirectMessage`, `PeerIncompatible`, `Peers`, `ServersChanged`…
  - **O core não produz texto para o usuário.** As frases (no CLI, em português) ficam na interface, em `p2p-cli/src/render.rs`.
- **Serializáveis:** comandos e eventos implementam `serde`. É assim que o [`anarchord-agent`](CLI-e-TUI#anarchord-agent-nó-sem-interface) os expõe em JSON.
- **O loop não é `Send`:** os fluxos de áudio do sistema ficam presos à thread. Por isso ele roda com `.await` na tarefa principal (ou numa `LocalSet`), e a interface em outra tarefa.
- **Assistir tela:** `WatchScreen` leva o canal da janela de vídeo. Quando a janela fecha, o core sai da transmissão sozinho. Sem canal (controle remoto), o core só conta os quadros.

## p2p-core

| Módulo | Responsabilidade |
|---|---|
| `runtime/` | Loop de eventos e estado do nó, dividido por assunto: `network`, `chat`, `dm`, `voice`, `screen`, `servers`, `files`, `discovery` |
| `wire.rs` | Motor de protocolo versionado (`v1..=v2`), negociação de versões e capacidades (`ProtocolCapabilities`), compatibilidade `N`/`N-1`, `Incoming::Unknown` e bytes canônicos das assinaturas ([Rede](Rede#formato-das-mensagens)) |
| `identity.rs` | Par de chaves Ed25519, perfil, lista de amigos e persistência ([Identidade](Identidade)) |
| `node.rs` | Monta o `Swarm` do libp2p: porta compartilhada TCP/QUIC, Identify estendido com versões/capacidades, DHT, relay opcional, modo laboratório ([Rede](Rede)) |
| `dm.rs` | Mensagens Diretas 1:1 E2EE com Forward Secrecy (X25519 efêmero + ChaCha20-Poly1305), Mailbox Offline Store-and-Forward via Guardiões Amigos (`Sign-then-Seal`) e Firewall Assimétrico de DMs |
| `config.rs` | Configuração persistente agnóstica ao SO (`config.json`): cotas da Mailbox, limites do Firewall de DMs, `BandwidthConfig` (*token bucket* no enxame de arquivos e limitador global de transporte `BandwidthTransport`/`BandwidthMuxer`/`BandwidthSubstream` sem isenções de protocolo) e rede |
| `sniffer.rs` | Dissecador criptográfico bruto de pacotes (`packets.jsonl` / `packets.log`) para auditoria no `anarlab` |
| `protocol/behaviour.rs` | `AppBehaviour`: a composição de behaviours do libp2p |
| `bootstrap.rs` · `tracker.rs` | Bootstraps do IPFS e trackers públicos embutidos; cliente de tracker UDP ([Descoberta](Descoberta-e-NAT)) |
| `relay.rs` | `RelayManager`: escolhe relays e controla reservas ([NAT](Descoberta-e-NAT#nat-autonat-relay-e-hole-punching)) |
| `voice.rs` | `VoicePacket`, Opus, VAD, `JitterBuffer`, `VoiceEngine` (cpal) ([Voz](Voz)) |
| `screen/` | Compartilhamento de tela, separado por plataforma ([Tela](Compartilhamento-de-Tela)) |
| `files/` | Enxame de arquivos: CID, manifesto, armazenamento, protocolos `/anarchord/files/2` e `/1`, motor ([Arquivos](Transferencia-de-Arquivos)) |
| `file_transfer.rs` | Nome seguro e destino sem sobrescrever para arquivos recebidos |
| `community/` | Espaços, cadeia de configuração, certificados de moderador, grupo MLS ([Servidores](Servidores-e-Moderacao)) |
| `api.rs` | `ChatMessage` assinada e verificada, conversão pubkey ↔ PeerId |

### Divisão por plataforma

O core precisa compilar em desktop e mobile. Código específico de sistema operacional fica atrás de um trait comum, com a implementação escolhida por `#[cfg(target_os = ...)]`, e dependências que só existem em desktop ficam em `[target.'cfg(...)'.dependencies]`.

O exemplo implementado é a captura de tela:

```
screen/capture/
├── mod.rs        trait CaptureSource + seleção por plataforma
├── desktop.rs    Windows / Linux / macOS (xcap)          ← só compila em desktop
└── external.rs   frames entregues pelo app (Android/iOS) ← compila em todas
```

## Interfaces

| Crate | Arquivo | Responsabilidade |
|---|---|---|
| `p2p-cli` | `main.rs` | Argumentos, ponte TUI ↔ core (`bridge`), texto digitado → `CoreCommand` (`parse_user_input`) |
| | `render.rs` | Texto em português de cada `CoreEvent` (incluindo versões e capacidades em `/peers` e aviso único de versão incompatível) |
| | `ui/` | TUI Ratatui: tela, barra de entrada com histórico e Tab, menus |
| | `spaces.rs` | Parser dos comandos `/server ...` |
| | `screen_viewer.rs` | Janela minifb que decodifica (com o `ScreenDecoder` do core) e exibe a tela de outro par |
| `p2p-agent` | `main.rs` | Nó sem interface: `CoreCommand` em JSON no stdin, `CoreEvent` em JSON no stdout ([laboratório](Laboratorio-de-Testes), bots) |

## Threads e tarefas em execução

| Execução | Tipo | O que faz |
|---|---|---|
| Loop do core (`runtime`) | tarefa principal | `tokio::select!` sobre comandos da interface, eventos do Swarm, áudio e quadros a publicar, manifestos prontos e timers |
| Interface | tarefa tokio | TUI (desenha e lê teclado/mouse) ou o agente (stdin/stdout) |
| Trackers | thread de bloqueio | Anuncia e consulta os trackers configurados |
| Manifesto de arquivo | thread de bloqueio | Lê o arquivo e calcula os CIDs dos pedaços ao compartilhar |
| Captura de microfone | thread do cpal + thread de codificação | Frames de 20 ms → VAD → Opus |
| Reprodução de áudio | thread do cpal | Toca as amostras recebidas |
| Sintetizador (agente `--synth-audio`) | thread | Gera melodia e codifica em Opus a cada 20 ms |
| Captura de tela | 2 threads | Captura (fonte da plataforma) e codificação H.264 |
| Viewer de tela (CLI) | thread | Decodifica e desenha a janela minifb |

O Swarm do libp2p só é tocado pelo loop do core. O resto conversa por canais (`tokio::sync::mpsc` e `std::sync::mpsc`).

## O caminho de uma mensagem de chat

```mermaid
sequenceDiagram
    participant U as Alice
    participant T as TUI (Alice)
    participant C as Core (Alice)
    participant G as Gossipsub
    participant CB as Core (Bob)
    participant TB as TUI (Bob)
    U->>T: digita "olá" + Enter
    T->>C: CoreCommand::SendMessage("olá")
    C->>C: ChatMessage assinada (bytes canônicos)
    C->>C: topic_wire_version(topic) → escolhe v2 (ou v1 se houver par N-1 na sala)
    C->>G: publish(p2p-anarchord/channel/geral, [versão][Chat][postcard])
    G-->>CB: Event::Message
    CB->>CB: wire::decode → Incoming::Chat → verifica assinatura e autor
    CB->>TB: CoreEvent::ChatMessage
    TB->>TB: render / mostra no chat
```

O tipo da mensagem vem no envelope ([formato das mensagens](Rede#formato-das-mensagens)). Em servidores, o conteúdo vai cifrado com MLS antes de publicar e é decifrado antes de decodificar.

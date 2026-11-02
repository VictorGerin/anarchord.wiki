# Arquitetura

[← Home](Home)

## Visão geral

```mermaid
flowchart TB
    subgraph CLI["p2p-cli (interface)"]
        TUI["ui.rs<br/>TUI Ratatui"]
        MAIN["main.rs<br/>loop de eventos"]
        PRES["presence.rs<br/>membros da sala"]
        VIEW["screen_viewer.rs<br/>janela minifb"]
    end
    subgraph CORE["p2p-core (lógica, multiplataforma)"]
        ID["identity.rs"]
        NODE["node.rs<br/>Swarm libp2p"]
        TRK["tracker.rs"]
        RELAY["relay.rs"]
        VOICE["voice.rs"]
        SCREEN["screen/<br/>encoder · decoder · capture"]
        FILES["file_transfer.rs"]
        COMM["community/<br/>cadeia · certificados · espaços"]
    end
    TUI <-->|UiEvent / UiAction| MAIN
    MAIN --> NODE
    MAIN --> TRK
    MAIN --> RELAY
    MAIN --> VOICE
    MAIN --> SCREEN
    MAIN --> COMM
    MAIN --> FILES
    MAIN --> PRES
    MAIN --> VIEW
    VIEW --> SCREEN
    NODE --> ID
```

O princípio do projeto é **toda a lógica no `p2p-core`**, com o CLI sendo só uma interface. Uma GUI futura (Tauri) e apps mobile devem reaproveitar o core sem reimplementar nada.

Hoje esse princípio está cumprido em boa parte, mas não totalmente: o **loop de eventos** que liga a rede às funcionalidades (decidir o que fazer com cada mensagem recebida, transferir arquivos, repassar quadros de vídeo) ainda mora no `main.rs` do CLI. O `api.rs` do core já define `CoreCommand` e `CoreEvent` como a futura API de alto nível, mas eles ainda não são usados. Ver [Limitações e roadmap](Limitacoes-e-Roadmap).

## p2p-core

| Módulo | Linhas | Responsabilidade |
|---|---|---|
| `identity.rs` | 315 | Par de chaves Ed25519, perfil e persistência em JSON/PEM ([Identidade](Identidade)) |
| `node.rs` | 252 | Monta o `Swarm` do libp2p, porta compartilhada TCP/QUIC, DHT, `agent_version` ([Rede](Rede)) |
| `protocol/behaviour.rs` | 16 | `AppBehaviour`: a composição de behaviours do libp2p |
| `bootstrap.rs` | 49 | Endereços de bootstrap da DHT Amino e lista de trackers |
| `tracker.rs` | 185 | Cliente UDP de tracker BitTorrent (BEP 15) ([Descoberta](Descoberta-e-NAT#trackers-bittorrent-bep-15)) |
| `relay.rs` | 196 | `RelayManager`: escolhe relays e controla reservas ([NAT](Descoberta-e-NAT#nat-autonat-relay-e-hole-punching)) |
| `voice.rs` | 606 | `VoicePacket`, Opus, VAD, `JitterBuffer`, `VoiceEngine` (cpal) ([Voz](Voz)) |
| `screen/` | 900 | Compartilhamento de tela, separado por plataforma ([Tela](Compartilhamento-de-Tela)) |
| `file_transfer.rs` | 205 | Mensagens e montagem de arquivos em blocos ([Arquivos](Transferencia-de-Arquivos)) |
| `community/` | 1954 | Espaços (Lobby e servidores), cadeia de configuração, certificados de moderador, registro de servidores ([Servidores](Servidores-e-Moderacao)) |
| `api.rs` | 140 | `ChatMessage` assinada e verificada, conversão pubkey ↔ PeerId, `CoreCommand`, `CoreEvent` |

### Divisão por plataforma

O core precisa compilar em desktop e mobile. Código específico de sistema operacional fica atrás de um trait comum, com a implementação escolhida por `#[cfg(target_os = ...)]`, e dependências que só existem em desktop ficam em `[target.'cfg(...)'.dependencies]`.

O exemplo implementado é a captura de tela:

```
screen/capture/
├── mod.rs        trait CaptureSource + seleção por plataforma
├── desktop.rs    Windows / Linux / macOS (xcap)          ← só compila em desktop
└── external.rs   frames entregues pelo app (Android/iOS) ← compila em todas
```

O `xcap` está declarado só para `windows`, `linux` e `macos` no `Cargo.toml`. Em Android/iOS, `list_screens()` devolve vazio e o app hospedeiro entrega os frames por `ExternalFrameSender`.

## p2p-cli

| Arquivo | Linhas | Responsabilidade |
|---|---|---|
| `main.rs` | 2453 | Argumentos, inicialização, **loop de eventos principal**, comandos do usuário e de servidor |
| `ui/` | 1864 | TUI Ratatui: tela (`mod.rs`), barra de entrada com histórico e Tab (`editor.rs`), menus (`menu.rs`) |
| `spaces.rs` | 218 | Parser dos comandos `/server` e troca do canal ativo |
| `presence.rs` | 137 | Cálculo de membros da sala |
| `screen_viewer.rs` | 129 | Janela minifb que exibe a tela de outro par |

## Threads e tarefas em execução

Um nó rodando tem várias linhas de execução em paralelo:

| Execução | Tipo | O que faz |
|---|---|---|
| Loop principal (`main.rs`) | tarefa tokio | `tokio::select!` sobre eventos do Swarm, ações da TUI, áudio a publicar, quadros de vídeo a publicar, timers |
| TUI (`ui.rs`) | tarefa tokio | Desenha a tela a cada evento e lê teclado/mouse a cada 50 ms |
| Trackers | tarefa tokio | Anuncia e consulta os trackers a cada 10 s |
| Captura de microfone | thread do cpal + thread de codificação | Frames de 20 ms → VAD → Opus |
| Reprodução de áudio | thread do cpal | Toca as amostras recebidas |
| Sintetizador (`--synth-audio`) | thread | Gera melodia e codifica em Opus a cada 20 ms |
| Captura de tela | 2 threads | Captura (fonte da plataforma) e codificação H.264 |
| Viewer de tela | thread | Decodifica e desenha a janela minifb |

A comunicação entre elas usa canais (`tokio::sync::mpsc` e `std::sync::mpsc`). O Swarm do libp2p só é tocado pelo loop principal.

## O caminho de uma mensagem de chat

```mermaid
sequenceDiagram
    participant U as Usuário (Alice)
    participant T as TUI
    participant M as Loop principal
    participant G as Gossipsub
    participant MB as Loop principal (Bob)
    participant TB as TUI (Bob)
    U->>T: digita "olá" + Enter
    T->>M: UiAction::SendMessage("olá")
    M->>M: parse_user_input → SendTextMessage
    M->>M: monta ChatMessage e assina
    M->>G: publish(p2p-anarchord/channel/geral, JSON)
    G-->>MB: Event::Message
    MB->>MB: tenta desserializar (Chat → Voz → Arquivo → Tela)
    MB->>TB: UiEvent::ChatMessage
```

Todas as mensagens de aplicação trafegam como **JSON** pelo Gossipsub. O receptor descobre o tipo tentando desserializar em sequência: `ChatMessage`, `VoicePacket`, `FileTransferMessage` e `ScreenPacket`. Ver [Rede e protocolos](Rede#mensagens-de-aplicação).

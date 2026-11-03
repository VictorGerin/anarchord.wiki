# Compartilhamento de tela

[← Home](Home) · Código: [`screen/`](https://github.com/VictorGerin/anarchord/tree/main/crates/p2p-core/src/screen), [`screen_viewer.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/screen_viewer.rs)

## Organização do módulo

```
p2p-core/src/screen/
├── mod.rs          API pública e pipeline de transmissão (ScreenCaptureEngine)
├── encoder.rs      RGBA → H.264/JPEG (FrameEncoder)          ─ todas as plataformas
├── decoder.rs      H.264/JPEG → RGBA (ScreenDecoder, KeyframeGate) ─ todas as plataformas
└── capture/
    ├── mod.rs      trait CaptureSource + seleção por #[cfg(target_os)]
    ├── desktop.rs  Windows / Linux / macOS via xcap
    └── external.rs frames entregues pelo app hospedeiro (Android / iOS)
```

O CLI só tem a janela (`screen_viewer.rs`, minifb), que recebe RGBA do `ScreenDecoder` e converte para o formato da janela.

## Pipeline de transmissão

```mermaid
flowchart LR
    subgraph T1["Thread de captura"]
        SRC["CaptureSource<br/>(desktop / external / sintético)"] --> DS["downscale_rgba<br/>(até max_width)"]
    end
    subgraph T2["Thread do encoder"]
        ENC["FrameEncoder<br/>RGBA→YUV (AVX2) → H.264"]
    end
    DS -->|"canal de 1 frame<br/>(só o mais recente)"| ENC
    ENC -->|ScreenPacket| MAIN["Loop principal"] -->|"Gossipsub<br/>p2p-anarchord/screens/&lt;stream&gt;"| NET(("rede"))
```

`ScreenCaptureEngine::start_with_source(fonte, identidade, fps, max_width, callback)` é o ponto central. `start_capture` (monitor) e `start_synthetic_video_stream` (bots/testes) só escolhem a fonte.

### 1. Fontes de captura (`CaptureSource`)

| Fonte | Plataforma | Como funciona |
|---|---|---|
| `desktop::MonitorSource` | Windows, Linux, macOS | Prefere `xcap` `video_recorder()`: uma **sessão contínua** (no Windows, Windows Graphics Capture) que entrega frames só quando a tela muda. Se não estiver disponível, cai para `capture_image()` a cada frame, ritmado pelo FPS. |
| `external::ExternalSource` | Todas (essencial em Android/iOS) | O app hospedeiro captura com a API da plataforma (MediaProjection, ReplayKit) e chama `ExternalFrameSender::push(w, h, rgba)`. Frames com tamanho errado são rejeitados. |
| `SyntheticSource` | Todas | Gradiente com barra animada 640×360, para bots (`anarchord-agent --synth-video`) e testes. Também é usada se o monitor pedido não existir. |

A troca para `video_recorder` foi o principal ganho de desempenho: `capture_image()` no Windows **recria a sessão de captura a cada chamada** (~33 ms por frame).

### 2. Redução de resolução

`downscale_rgba` reduz para no máximo `max_width` mantendo a proporção (vizinho mais próximo). Largura e altura saem **pares**, exigência do H.264 com YUV 4:2:0. Telas menores que `max_width` não são ampliadas.

A qualidade pedida pelo usuário vira largura em `max_width_for_quality`:

| Qualidade | 1080 | 720 | 540 | 480 | 360 | outro valor |
|---|---|---|---|---|---|---|
| `max_width` | 1920 | 1280 | 960 | 854 | 640 | usado como largura |

### 3. Encoder (`FrameEncoder`)

| Configuração openh264 | Valor | Por quê |
|---|---|---|
| `UsageType` | `CameraVideoRealTime` | ~2,5x mais rápido que `ScreenContentRealTime` ([medido](Benchmarks#configurações-do-encoder)) |
| `Complexity` | `Low` | Prioriza velocidade |
| Controle de taxa | `Bitrate`, ~0,1 bit/pixel/frame entre 1 e 8 Mbps | ≈2,8 Mbps em 720p30, ≈6,2 Mbps em 1080p30 (`target_bitrate_bps`) |
| Threads | até 4 (`available_parallelism`) | Em conteúdo de muito movimento, reduz o encode em ~1/3 |
| Conversão RGBA→YUV | `YUVBuffer::from_rgba8_source` | Caminho AVX2: 1,8 ms em vez de 13,6 ms (720p) |

**Keyframes por tempo:** o encoder força um keyframe (IDR) quando passou **1 segundo** desde o último (`keyframe_due`), e também no primeiro frame e em toda troca de resolução. O campo `is_keyframe` do pacote vem do tipo de frame que o encoder **realmente** gerou (`FrameType::IDR | I`).

**Tela parada:** a sessão contínua não entrega frames se nada muda. Nesse caso o encoder reenvia o último frame como keyframe uma vez por segundo, para que quem entrar na transmissão consiga ver a imagem.

**Fallback JPEG:** se o H.264 falhar ou devolver vazio, o frame vai como JPEG (qualidade 60), sempre marcado como keyframe.

### 4. Pacote

```rust
pub struct ScreenPacket {
    pub stream_id: String,        // "screen:<8 primeiros hex da pubkey>"
    pub sender_pubkey: String,
    pub sender_name: String,
    pub frame_seq: u64,
    pub width: u32,
    pub height: u32,
    pub timestamp_ms: u64,
    pub codec: VideoCodec,        // H264 | Jpeg
    pub is_keyframe: bool,
    pub video_data: Vec<u8>,
}
```

Publicado no [formato binário](Rede#formato-das-mensagens) no **tópico da stream**: `<tópico de telas>/<stream_id>` (no Lobby, `p2p-anarchord/screens/screen:ab12cd34`; num servidor, `p2p-anarchord/server/<id>/screens/<stream_id>`, cifrado com MLS).

## Anúncio e tópico por stream

O tópico de telas do espaço não carrega vídeo, só um **`ScreenAnnounce`** leve (`stream_id`, pubkey, nome, largura, altura) publicado a cada **2 s** por quem transmite. Os quadros vão no tópico da stream, e só quem está assistindo se inscreve nele, então quem não assiste não gasta banda com vídeo.

```mermaid
sequenceDiagram
    participant A as Alice (transmite)
    participant B as Bob
    A->>B: ScreenAnnounce (a cada 2 s, tópico de telas)
    Note over B: lista a stream e avisa
    B->>B: /screen watch Alice → inscreve em .../screen:ab12cd34
    A->>A: viu o novo inscrito → pede keyframe
    A->>B: keyframe + P-frames no tópico da stream
```

- **Keyframe imediato**: quando alguém se inscreve no tópico da minha stream, o encoder recebe `request_keyframe()` e o próximo quadro sai como keyframe, sem esperar o keyframe periódico.
- **Expiração**: uma stream sem anúncio há mais de **6 s** some da lista.
- **Saída**: ao fechar a janela, o nó cancela a inscrição no tópico da stream.
- **Assistir sem janela**: `CoreCommand::WatchScreen` sem canal de quadros (ex.: `anarchord-agent`) só conta os quadros (`ScreenEvent::FrameReceived` a cada 60). Com `--auto-accept`, o agente assiste toda stream anunciada. É o que o [laboratório](Laboratorio-de-Testes) usa para validar o vídeo entre NATs.
- **Janela fechada**: quando o usuário fecha a janela do viewer, o core percebe pelo canal de quadros e sai da transmissão sozinho.

## Recebimento e exibição

```mermaid
flowchart LR
    NET(("rede")) --> MAIN["Loop principal<br/>registra a stream"]
    MAIN --> GATE{"KeyframeGate"}
    GATE -->|"fila de 3 quadros"| VIEW["screen_viewer<br/>(thread)"]
    VIEW --> DEC["ScreenDecoder<br/>H.264/JPEG → RGBA"]
    DEC --> WIN["janela minifb"]
```

1. Todo `ScreenAnnounce` recebido registra (ou atualiza) a stream em `active_screen_streams`. Uma stream nova gera o aviso `📺 Nova tela compartilhada por 'Alice'`.
2. `/screen watch <nick|stream|pubkey>` inscreve no tópico da stream, abre a janela e passa a repassar os quadros dela.
3. O repasse passa pelo **`KeyframeGate`** para uma fila de **3 quadros** (`VIEWER_QUEUE_FRAMES`).

### Por que o KeyframeGate existe

Um P-frame H.264 só pode ser decodificado se o quadro anterior foi decodificado. Se a janela atrasar (ex.: o usuário arrasta a janela e o loop dela trava) e um quadro for descartado por fila cheia, os seguintes sairiam corrompidos. O gate:
- começa **esperando um keyframe** (quem entra no meio da transmissão não decodifica P-frames antes dele);
- depois de um descarte, **segura os P-frames** até o próximo keyframe (no máximo 1 s).

A fila curta mantém a latência baixa: com 30 quadros, o atraso podia acumular até 1 s.

### ScreenDecoder

`ScreenDecoder::decode(codec, dados) -> Option<&DecodedFrame>` devolve RGBA (`width`, `height`, `rgba`), reaproveitando o buffer entre quadros. Para H.264, decodifica unidade NAL por unidade NAL; se nenhuma gerar imagem, tenta o pacote inteiro. A janela converte RGBA para o formato `0RGB` do minifb e mostra no título o codec, a resolução, o FPS e os KB/s recebidos.

## Comandos

| Comando | Efeito |
|---|---|
| `/screen list` | Lista monitores locais |
| `/screen start [monitor] [qualidade]` | Transmite (padrão: monitor 0, 720p, 30 FPS) |
| `/screen stop` | Para a transmissão |
| `/screen watch <nick>` | Abre a janela com a tela de outro par (ESC fecha) |
| `anarchord-agent --synth-video` | Transmite vídeo sintético ao iniciar |

Parar e começar de novo rapidamente é seguro: cada sessão tem a própria flag de parada, então as threads da sessão anterior sempre encerram.

## Desempenho

~28 FPS em 720p e ~19 FPS em 1080p com conteúdo típico de tela. Antes das otimizações: 10 e 5 FPS. Detalhes e metodologia em [Benchmarks](Benchmarks).

Próximo passo previsto: encoder H.264 **por hardware** em cada plataforma (Media Foundation, VideoToolbox, MediaCodec, VA-API), com o openh264 como fallback, seguindo a mesma divisão por plataforma da captura.

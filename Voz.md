# Voz

[← Home](Home) · Código: [`voice.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/voice.rs), [`runtime/voice.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/runtime/voice.rs)

## Pipeline

```mermaid
flowchart LR
    MIC["Microfone<br/>(cpal)"] -->|"frames de 960 amostras<br/>(20 ms @ 48 kHz)"| VAD{"VAD<br/>energia ≥ 8?"}
    VAD -->|não| X["descarta"]
    VAD -->|sim| OPUS["Opus<br/>(VoIP)"]
    OPUS --> PKT["VoicePacket<br/>binário (postcard)"]
    PKT --> GS["Gossipsub<br/>voice/&lt;sala&gt;"]
    GS --> JB["JitterBuffer<br/>(por remetente)"]
    JB --> DEC["Opus decode<br/>(por remetente)"]
    DEC --> OUT["Alto-falante<br/>(cpal)"]
```

### Formato de áudio

| Parâmetro | Valor |
|---|---|
| Taxa de amostragem | 48 kHz (`SAMPLE_RATE`) |
| Canais | 1, mono (`CHANNELS`) |
| Tamanho do frame | 960 amostras = 20 ms (`FRAME_SIZE`) |
| Codec | Opus (crate `opus1`, modo `Application::Voip`); PCM 16-bit como fallback |

O Opus reduz um frame de 1920 bytes (PCM 16-bit) para cerca de 100 a 200 bytes.

## Captura

`VoiceEngine::start()` abre o microfone e o alto-falante padrão do sistema com o `cpal` (WASAPI no Windows, ALSA no Linux, CoreAudio no macOS). O callback do microfone acumula amostras e envia frames de 960 por um canal.

Uma thread consome esses frames:
1. Se o microfone está mutado (`/mute`), descarta.
2. Calcula a energia do frame (VAD): `RMS × 250`, limitado a 0–100 (`calculate_vad_energy`).
3. Só envia se a energia for **≥ 8**, o que corta silêncio e ruído de fundo.
4. Codifica em Opus e monta o `VoicePacket` com número de sequência.

```rust
pub struct VoicePacket {
    pub channel_id: String,
    pub sender_pubkey: String,
    pub sender_name: String,
    pub sequence: u64,        // detecta perda e reordena
    pub timestamp_ms: u64,
    pub audio_data: Vec<u8>,  // Opus ou PCM 16-bit
    pub energy_level: u8,     // VAD 0–100
    pub codec: AudioCodec,    // Opus | Pcm16
}
```

O loop principal publica o pacote no tópico da sala de voz atual (`p2p-anarchord/voice/<sala>`). Fora de uma sala, o áudio é descartado.

## Recebimento e reprodução

Para cada remetente o nó mantém um `JitterBuffer` (capacidade 10) e um decoder Opus próprios.

- **`JitterBuffer::push`**: descarta pacotes atrasados (sequência ≤ última tocada) e, se estiver cheio, descarta o mais antigo.
- **`JitterBuffer::pop_next`**: devolve o próximo pacote na sequência. Se ele não chegou mas há pelo menos metade da capacidade acumulada, pula a lacuna e toca o seguinte.

As amostras decodificadas vão para a fila de reprodução do alto-falante.

### Quem está falando

Cada pacote recebido marca o remetente como "falando". A cada 200 ms o nó verifica quem não envia nada há mais de **600 ms** e marca como "parou de falar". Isso alimenta o indicador da TUI e as mensagens do daemon (`🔊 [VOZ] Alice começou a falar...`).

## Comandos

| Comando | Efeito |
|---|---|
| `/voice join <sala>` | Entra na sala (inscreve no tópico) |
| `/voice leave` | Sai da sala |
| `/mute` | Liga/desliga o microfone |
| `/devices` | Lista microfones e alto-falantes |
| `--auto-voice <sala>` | Entra na sala ao iniciar |
| `anarchord-agent --synth-audio` | Transmite uma melodia chiptune gerada (bots e testes) |

O `anarchord-agent` só abre o áudio do sistema com `--audio`. Isso evita loops de erro do ALSA em servidores e contêineres sem placa de som.

## Limitações conhecidas

- **Formato do dispositivo**: o `cpal` abre o dispositivo na configuração padrão dele, que muitas vezes é estéreo e/ou 44,1 kHz, mas o código trata as amostras como mono 48 kHz. Pode distorcer o tom e a velocidade do áudio.
- **Sem mixagem**: amostras de várias pessoas falando ao mesmo tempo são **enfileiradas** uma depois da outra, não somadas. Com duas pessoas falando, o atraso cresce.
- **Reprodução ineficiente**: a fila de reprodução remove amostras do início de um `Vec` (`remove(0)`), que é O(n) por amostra.
- O jitter buffer só libera pacotes quando chega um pacote novo, não por relógio.

Ver [Limitações e roadmap](Limitacoes-e-Roadmap).

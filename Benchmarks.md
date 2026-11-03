# Benchmarks

[← Home](Home)

Medições feitas em 2026-11-02, em release, num notebook Windows 11 com 20 GB de RAM e monitor 1920×1080, usando as [ferramentas de medição](Testes#ferramentas-de-medição-examples). Os números variam com a CPU e o conteúdo da tela; servem para comparar versões e configurações.

## Compartilhamento de tela: pipeline completo

`moving_window` (texto rolando e uma janela se movendo, em tela cheia) + `screen_capture_check` (captura → encode → pacote, 5 s):

| Resolução | Antes da otimização | Depois | Ganho |
|---|---|---|---|
| 720p | 10,4 FPS | **27,6–28,8 FPS** | ~2,7x |
| 1080p | 5,4 FPS | **18,4–20,4 FPS** | ~3,5x |

O alvo é 30 FPS. Tamanho médio dos pacotes: ~5 KB em 720p e ~11 KB em 1080p.

## Etapas do pipeline (versão antiga)

`screen_profile` com rolagem simulada, antes das otimizações. Foi esta medição que mostrou onde estavam os gargalos:

| Etapa | 720p | 1080p |
|---|---|---|
| Captura (`xcap capture_image`) | 31–35 ms | 33 ms |
| Redução de resolução | 2,4 ms | — |
| RGBA→YUV (`from_rgb_source`) | 6,7 ms | 15 ms |
| Encode H.264 (`ScreenContentRealTime`) | 37–46 ms | 70 ms |
| JSON (serializar + desserializar) | < 0,1 ms | < 0,1 ms |
| Decode H.264 | 1,8 ms | 3,4 ms |
| YUV→RGB para a janela | 2,1 ms | 4,5 ms |

A rede e o receptor nunca foram o gargalo. O custo estava todo no envio: captura e encode.

## Configurações do encoder

`encoder_profile`, YUV + encode por frame, com rolagem simulada sobre uma captura real:

| Configuração | 720p | 1080p |
|---|---|---|
| Screen, sem controle de taxa, Medium (antiga) | 53,9 ms (19 FPS) | 84,1 ms (12 FPS) |
| Screen, sem controle de taxa, Low | 37,5 ms (27 FPS) | 78,5 ms (13 FPS) |
| Screen, Bitrate 3 Mbps, Low | 40,4 ms (25 FPS) | 86,1 ms (12 FPS) |
| **Camera, Bitrate 3 Mbps, Low** | **23,0 ms (43 FPS)** | **47,2 ms (21 FPS)** |
| Camera, Bitrate 3 Mbps, Low, 4 threads | 21,8 ms (46 FPS) | 45,6 ms (22 FPS) |

Com **ruído** (todos os pixels mudando a cada frame, o pior caso), em 720p:

| Configuração | YUV + encode |
|---|---|
| Antiga | 303 ms (3 FPS) |
| Camera, Low | 97 ms (10 FPS) |
| Camera, Low, 4 threads | 66 ms (15 FPS) |

Threads quase não ajudam em conteúdo de tela comum, mas ajudam bastante em conteúdo pesado. Por isso o encoder usa até 4. Para conteúdo pesado a 30 FPS, o caminho é o encoder por hardware.

## Conversão RGBA→YUV

| Resolução | `from_rgb_source` (genérica) | `from_rgba8_source` (AVX2) |
|---|---|---|
| 720p | 13,6 ms | **1,8 ms** |
| 1080p | 32,7 ms | **4,0 ms** |

## Tamanho dos quadros

| | 720p | 1080p |
|---|---|---|
| Keyframe H.264 | 53–66 KB | 91–115 KB |
| Keyframe em JSON | ~190 KB | ~340 KB |
| P-frame (rolagem) | 3–7 KB | 4–10 KB |

O JSON multiplicava o tamanho por ~3,5 porque bytes viravam números em texto. Mesmo assim, nenhum pacote passou do limite de 1 MB do Gossipsub.

> Essas medições são de antes do [formato binário](Rede#formato-das-mensagens). Hoje o quadro trafega com o tamanho do vídeo mais algumas dezenas de bytes (um keyframe de ~96 KB em 1080p ocupa ~96 KB, não ~340 KB).

## Rede

| Medição | Resultado |
|---|---|
| Conexões com a DHT Amino após 90 s | 667 (antes da correção: 0) |
| Reservas em relays públicos atrás de NAT doméstico | 2 aceitas em segundos |
| Ping entre dois nós na mesma máquina | ~0,2–0,4 ms |

# Limitações conhecidas e roadmap

[← Home](Home)

Lista honesta do que ainda não funciona bem, agrupada por gravidade. Os itens vêm da análise do código; cada um aponta para a página que explica o contexto.

## 🔴 Segurança

| Problema | Onde | Página |
|---|---|---|
| Nome do arquivo recebido usado sem sanitização: pode gravar fora de `downloads/`. Com o aceite automático do daemon, qualquer par grava arquivos na máquina do daemon. | `main.rs` | [Arquivos](Transferencia-de-Arquivos#limitações-e-riscos) |
| Assinatura das mensagens de chat não é verificada, e `author_pubkey` não é ligado ao PeerId de quem publicou: dá para se passar por outra pessoa. | `main.rs` | [Chat](Chat-e-Salas#mensagem-de-chat) |
| Gossipsub em `ValidationMode::Permissive` (aceita mensagens sem assinatura). O ideal é `Strict`. | `node.rs` | [Rede](Rede#gossipsub) |
| Arquivos e vídeo trafegam em tópicos globais: todo nó recebe tudo de todos. | `main.rs` | [Rede](Rede#tópicos) |
| Ofertas de arquivo sem limite de tamanho; o arquivo inteiro fica em memória. | `file_transfer.rs` | [Arquivos](Transferencia-de-Arquivos#limitações-e-riscos) |
| Chave privada da identidade em texto puro no disco. | `identity.rs` | [Identidade](Identidade#arquivo-de-identidade) |

## 🟠 Funcionamento e desempenho

| Problema | Página |
|---|---|
| Envio de arquivo bloqueia o loop principal (pausa de 20 ms por bloco dentro do loop). | [Arquivos](Transferencia-de-Arquivos#limitações-e-riscos) |
| O cliente de tracker usa socket UDP bloqueante dentro de uma tarefa tokio (até 3 s por tracker). | [Descoberta](Descoberta-e-NAT#trackers-bittorrent-bep-15) |
| Áudio: formato do dispositivo pode não ser mono 48 kHz; sem mixagem entre falantes; fila de reprodução O(n). | [Voz](Voz#limitações-conhecidas) |
| JSON para dados binários: ~3,5x mais banda em vídeo, ~4x em arquivos. | [Rede](Rede#mensagens-de-aplicação) |
| O tipo da mensagem é descoberto tentando desserializar em sequência, em vez de pelo tópico. | [Arquitetura](Arquitetura#o-caminho-de-uma-mensagem-de-chat) |
| Encoder por software limita 1080p a ~19 FPS e conteúdo pesado a ~10–15 FPS. | [Benchmarks](Benchmarks) |
| Hole punching (DCUtR) ainda não validado entre duas redes reais. | [NAT](Descoberta-e-NAT#nat-autonat-relay-e-hole-punching) |

## 🟡 Estrutura e manutenção

| Problema | Página |
|---|---|
| O loop de eventos (~1800 linhas) fica no `main.rs` do CLI; a GUI futura teria que reimplementá-lo. `CoreCommand`/`CoreEvent` existem em `api.rs`, mas não são usados. | [Arquitetura](Arquitetura) |
| O tratamento de comandos do modo daemon está duplicado e desligado (`if args.daemon && false`). | [CLI](CLI-e-TUI#modo-daemon) |
| O loop principal não tem testes de unidade: só suas partes extraídas (presença, parser, TUI). | [Testes](Testes) |
| Servidores e moderação não estão ligados à rede nem à interface. | [Servidores](Servidores-e-Moderacao) |
| As redes "NAT" do teste Docker não fazem NAT de verdade. | [Testes](Testes#e2e-com-docker) |

## Roadmap

**Concluído**
- Fase 1: identidade, transportes, descoberta (mDNS, DHT, trackers), porta compartilhada, relay e AutoNAT
- Fase 2: chat em canais com presença, TUI, transferência de arquivos
- Fase 3: voz com Opus, VAD e jitter buffer
- Fase 4: compartilhamento de tela H.264 (~28 FPS em 720p), módulo de tela multiplataforma no core

**Próximos passos sugeridos**
1. Corrigir os itens de segurança (sanitizar nomes de arquivo, verificar assinaturas, Gossipsub `Strict`).
2. Levar o loop de eventos para o core, atrás de `CoreCommand`/`CoreEvent`, deixando o CLI só como interface.
3. Formato binário (ex.: bincode/CBOR) para as mensagens, com o tipo definido pelo tópico.
4. Transferência de arquivos por stream direto (request-response do libp2p), fora do loop principal.
5. Encoder H.264 por hardware em cada plataforma (Media Foundation, VideoToolbox, MediaCodec, VA-API), com openh264 como fallback.
6. Corrigir o áudio: abrir o dispositivo em mono 48 kHz (ou reamostrar) e mixar falantes.

**Fase 5 (planejada)**
- GUI desktop com Tauri usando o core
- Servidores com manifesto assinado na rede e aplicação de bans
- Histórico de mensagens offline (SQLite ou CRDT)
- Apps mobile (a captura de tela já tem o caminho `external` para Android/iOS)

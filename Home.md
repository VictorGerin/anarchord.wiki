# Wiki do Anarchord

**Anarchord** é um "Discord sem servidor": chat em canais, voz, compartilhamento de tela e transferência de arquivos entre pares, sem nenhum servidor central. Cada usuário é identificado por um par de chaves Ed25519 e os nós se encontram e conversam direto pela rede P2P ([libp2p](https://libp2p.io/)).

O projeto é um workspace Rust com três crates:

| Crate | Papel |
|---|---|
| [`p2p-core`](Arquitetura#p2p-core) | Toda a lógica: identidade, rede, descoberta, chat, voz, tela, arquivos, moderação. Projetado para ser **multiplataforma** (Windows, Linux, macOS, Android, iOS). |
| [`p2p-cli`](CLI-e-TUI) | Interface para pessoas: TUI no terminal (Ratatui) e janela de vídeo. Usa o core como biblioteca. |
| [`p2p-agent`](CLI-e-TUI#anarchord-agent-nó-sem-interface) | `anarchord-agent`: nó sem interface, controlado por JSON no stdin/stdout (bots e o [laboratório de testes](Laboratorio-de-Testes)). |

## Páginas

**Visão geral**
- [Arquitetura](Arquitetura): o core como biblioteca (`CoreCommand`/`CoreEvent`), módulos, threads e o caminho de uma mensagem
- [Primeiros passos](Primeiros-Passos): compilar, rodar, conectar dois nós

**Rede**
- [Identidade](Identidade): chaves Ed25519, arquivo de identidade, PeerId e `agent_version`
- [Rede e protocolos](Rede): transportes, behaviours do libp2p, Gossipsub, tópicos e o formato binário das mensagens
- [Descoberta e NAT](Descoberta-e-NAT): mDNS, DHT Amino do IPFS, trackers BitTorrent, AutoNAT, relay e hole punching

**Funcionalidades**
- [Chat e salas](Chat-e-Salas): mensagens de texto, canais e presença na sala
- [Voz](Voz): captura, Opus, VAD, jitter buffer e reprodução
- [Compartilhamento de tela](Compartilhamento-de-Tela): captura por plataforma, H.264, keyframes e viewer
- [Transferência de arquivos](Transferencia-de-Arquivos): enxame com CID (formato do IPFS), pedaços direto entre pares, retomada
- [Servidores e moderação](Servidores-e-Moderacao): manifesto de servidor assinado e ações de moderação

**Uso, qualidade e desempenho**
- [CLI e TUI](CLI-e-TUI): argumentos, comandos e a interface do terminal
- [Testes](Testes): suítes, como rodar e ferramentas de medição
- [Laboratório de testes distribuídos](Laboratorio-de-Testes): nós em contêineres atrás de NATs reais, numa rede isolada
- [Benchmarks](Benchmarks): medições de desempenho (vídeo, encoder, captura)
- [Limitações conhecidas e roadmap](Limitacoes-e-Roadmap)

## Estado atual em uma tabela

| Funcionalidade | Estado |
|---|---|
| Identidade Ed25519 persistente | ✅ Funciona |
| Conexão TCP + QUIC criptografada (Noise / TLS) | ✅ Funciona |
| Descoberta: mDNS (LAN), DHT Amino, trackers BitTorrent | ✅ Funciona |
| Relay + hole punching (DCUtR) atrás de NAT | ✅ Validado no [laboratório](Laboratorio-de-Testes) com NATs reais (cone: conexão direta; simétrico: relay); reservas em relays públicos confirmadas na internet |
| Chat em canais com presença na sala | ✅ Funciona, com assinatura verificada e autor ligado a quem publicou |
| Voz com Opus | ✅ Funciona, com [limitações de áudio](Voz#limitações-conhecidas) |
| Compartilhamento de tela H.264 | ✅ ~28 FPS em 720p, ~19 FPS em 1080p ([benchmarks](Benchmarks)) |
| Transferência de arquivos em enxame | ✅ Funciona: pedaços direto entre pares, quem baixou distribui, retomada, cifrada em servidores |
| Servidores (Lobby + servidores, cadeia de configuração, moderadores com certificado, bans com prazo, allow-list) | ✅ Funciona ([detalhes](Servidores-e-Moderacao)) |
| Criptografia de ponta a ponta nos servidores (MLS): chat, voz e tela; ban remove do grupo | ✅ Funciona; entrar e remover dependem do dono online |
| TUI com menus (F1), menus de contexto, histórico e Tab | ✅ Funciona |
| Core como biblioteca (`CoreCommand`/`CoreEvent`) e formato binário | ✅ Funciona |
| Laboratório de testes distribuídos (13 cenários) | ✅ Funciona |
| GUI desktop (Tauri) e mobile | ⏳ Planejado |

# Wiki do Anarchord

**Anarchord** é um "Discord sem servidor": chat em canais, mensagens diretas 1:1 cifradas ( com entrega offline via guardiões amigos), voz, compartilhamento de tela e transferência de arquivos entre pares, sem nenhum servidor central. Cada usuário é identificado por um par de chaves Ed25519 e os nós se encontram e conversam direto pela rede P2P ([libp2p](https://libp2p.io/)).

O projeto é um workspace Rust com três crates:

| Crate | Papel |
|---|---|
| [`p2p-core`](Arquitetura#p2p-core) | Toda a lógica: identidade, amigos, DMs E2EE, mailbox offline, firewall, rede, descoberta, chat, voz, tela, arquivos, moderação e sniffer de pacotes. Projetado para ser **multiplataforma** (Windows, Linux, macOS, Android, iOS). |
| [`p2p-cli`](CLI-e-TUI) | Interface para pessoas: TUI no terminal (Ratatui) e janela de vídeo. Usa o core como biblioteca. |
| [`p2p-agent`](CLI-e-TUI#anarchord-agent-nó-sem-interface) | `anarchord-agent`: nó sem interface, controlado por JSON no stdin/stdout (bots e o [laboratório de testes](Laboratorio-de-Testes)). |

## Páginas

**Visão geral**
- [Arquitetura](Arquitetura): o core como biblioteca (`CoreCommand`/`CoreEvent`), módulos, threads e o caminho de uma mensagem
- [Primeiros passos](Primeiros-Passos): compilar, rodar, conectar dois nós

**Rede**
- [Identidade](Identidade): chaves Ed25519, arquivo de identidade, lista de amigos, PeerId e `agent_version`
- [Rede e protocolos](Rede): transportes, behaviours do libp2p, Gossipsub, tópicos e o formato binário das mensagens
- [Descoberta e NAT](Descoberta-e-NAT): mDNS, DHT Amino do IPFS, trackers BitTorrent, AutoNAT, relay e hole punching

**Funcionalidades**
- [Chat e salas](Chat-e-Salas): mensagens de texto, canais, DMs 1:1 E2EE, mailbox offline e presença na sala
- [Voz](Voz): captura, Opus, VAD, jitter buffer e reprodução
- [Compartilhamento de tela](Compartilhamento-de-Tela): captura por plataforma, H.264, keyframes e viewer
- [Transferência de arquivos](Transferencia-de-Arquivos): enxame com CID (formato do IPFS), pedaços direto entre pares, retomada
- [Servidores e moderação](Servidores-e-Moderacao): manifesto de servidor assinado e ações de moderação

**Uso, qualidade e desempenho**
- [CLI e TUI](CLI-e-TUI): argumentos, comandos e a interface do terminal
- [Testes](Testes): suítes, como rodar e ferramentas de medição
- [Laboratório de testes distribuídos](Laboratorio-de-Testes): nós em contêineres atrás de NATs reais, numa rede isolada, com sniffer de pacotes brutos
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
| Lista de amigos (`identity.json`) com presença online/offline em tempo real e menus na TUI ([#34](https://github.com/VictorGerin/anarchord/issues/34), [#35](https://github.com/VictorGerin/anarchord/issues/35)) | ✅ Funciona |
| Mensagens diretas (DMs) 1:1 E2EE com chaves de sessão efêmeras (Forward Secrecy) ([#36](https://github.com/VictorGerin/anarchord/issues/36)) | ✅ Funciona (`X25519` + `HKDF-SHA256` + `ChaCha20-Poly1305`) |
| Mailbox offline descentralizada via guardiões amigos (`Sign-then-Seal`, delegação orientada a eventos, `ReceiptAck`) ([#37](https://github.com/VictorGerin/anarchord/issues/37)) | ✅ Funciona |
| Configuração agnóstica ao SO (`config.json` / `/config`) e Firewall Assimétrico de DMs (`Friends` vs `Strangers`, bloqueio progressivo, `/firewall`) ([#38](https://github.com/VictorGerin/anarchord/issues/38), [#48](https://github.com/VictorGerin/anarchord/issues/48)) | ✅ Funciona |
| TUI com menus (F1), menus de contexto, espaço `@Amigo`, histórico e Tab | ✅ Funciona |
| Core como biblioteca (`CoreCommand`/`CoreEvent`), formato binário e sniffer de pacotes (`sniffer.rs`) | ✅ Funciona |
| Laboratório de testes distribuídos (15 cenários + sniffer de pacotes brutos `packets.jsonl`) | ✅ Funciona |
| GUI desktop (Tauri) e mobile | ⏳ Planejado |

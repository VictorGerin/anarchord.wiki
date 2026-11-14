# Limitações conhecidas e roadmap

[← Home](Home)

Lista honesta do que ainda não funciona bem, agrupada por gravidade. Cada item aponta para a página com o contexto.

> **Acompanhamento nas [issues do GitHub](https://github.com/VictorGerin/anarchord/issues).** Cada problema e cada item do roadmap tem uma issue com proposta e **critério de aceite**. Filtros: [segurança](https://github.com/VictorGerin/anarchord/issues?q=is%3Aopen+label%3Aarea%3Aseguranca) · [rede](https://github.com/VictorGerin/anarchord/issues?q=is%3Aopen+label%3Aarea%3Arede) · [servidores](https://github.com/VictorGerin/anarchord/issues?q=is%3Aopen+label%3Aarea%3Aservidores) · [enxame](https://github.com/VictorGerin/anarchord/issues?q=is%3Aopen+label%3Aarea%3Aenxame) · [laboratório](https://github.com/VictorGerin/anarchord/issues?q=is%3Aopen+label%3Aarea%3Alab) · [limitações conhecidas](https://github.com/VictorGerin/anarchord/issues?q=is%3Aopen+label%3Alimitacao) · [prioridade alta](https://github.com/VictorGerin/anarchord/issues?q=is%3Aopen+label%3Aprioridade%3Aalta). Um commit que resolve uma issue a fecha com `fixes #N`. Marcos em [milestones](https://github.com/VictorGerin/anarchord/milestones); princípios em [Princípios e modelo de ameaças](Principios-e-Modelo-de-Ameacas).

## 🔴 Segurança

| Problema | Onde | Página |
|---|---|---|
| Chaves privadas (identidade e chave do servidor) em texto puro no disco. Quem copia a chave do servidor vira o dono. [#45](https://github.com/VictorGerin/anarchord/issues/45) | `identity.rs`, `community/` | [Identidade](Identidade#arquivo-de-identidade) |
| Entrar e ser removido do grupo cifrado de um servidor depende do dono online. Até a remoção, o banido é só ignorado (ainda decifra). [#42](https://github.com/VictorGerin/anarchord/issues/42) | `community/e2ee.rs` | [Servidores](Servidores-e-Moderacao#criptografia-de-ponta-a-ponta-mls) |
| Ataque Sybil na DHT: muitos PeerIds falsos anunciados na chave de um servidor podem impedir quem entra de achar os membros (negação de serviço, sem falsificação). [#3](https://github.com/VictorGerin/anarchord/issues/3) | `runtime/servers.rs` | [Servidores](Servidores-e-Moderacao#criptografia-de-ponta-a-ponta-mls) |
| Reutilização de chaves Ed25519 para assinatura e cifra de DMs via conversão Montgomery sem separação de chaves e sem rotação. [#69](https://github.com/VictorGerin/anarchord/issues/69) | `identity.rs`, `dm.rs` | [Identidade](Identidade) |

### Corrigidos recentemente
- ~~Arquivos num tópico global~~: enxame de arquivos particionado em tópicos Gossipsub dedicados por arquivo (`anarchord/file/<cid>`) ([#66](https://github.com/VictorGerin/anarchord/issues/66)).
- ~~Welcome do MLS aceito de qualquer um~~: só do dono registrado na cadeia, conferindo credencial e chave de assinatura. Um grupo falso com o id público do servidor não atrai mais ninguém.
- ~~Commit falso derrubando o grupo de todos~~: "fora de sincronia" só é considerado vindo do dono.
- ~~Assinatura de chat ambígua (`"canal:texto:data"`)~~ e ~~assinaturas sobre JSON~~: bytes canônicos (postcard) com prefixo de domínio.
- ~~Assinatura do chat não verificada / personificação~~: `ChatMessage::verify` exige assinatura válida e que o autor seja quem publicou.
- ~~Gossipsub `Permissive`~~: agora `Strict`.
- ~~Moderador revogado mantendo efeito com datas falsas~~: a cadeia ordena por posição, não por data.
- ~~Nome de arquivo recebido sem sanitização~~: nome seguro, sem sobrescrever, sempre dentro de `downloads/`.
- ~~Tela do Lobby num tópico global~~: anúncio a cada 2 s e quadros num tópico por stream, só para quem assiste.
- ~~Servidor fechado legível por quem está fora~~ e ~~banido continuando a falar na voz e na tela~~: conteúdo de servidor cifrado com MLS, e o banido é removido do grupo.
- ~~Envelope offline entregue duplicado após reinício quando múltiplos guardiões alternam online/offline~~: `delivered_ids` e `acks` (`ReceiptAck`) persistidos em `mailbox.json`, garantindo deduplicação e reemissão do ACK após reiniciar o nó ([#37](https://github.com/VictorGerin/anarchord/issues/37)).
- ~~Guardião amigo que fica online depois do envio da DM offline não recebia delegação sem republicação periódica~~: delegação 100% orientada a eventos via `delegated_guardians` em `mailbox.json` — o remetente registra quais amigos já foram solicitados como guardiões para cada envelope e delega uma única vez quando um amigo entra online no tópico `mailbox/v1` ([#37](https://github.com/VictorGerin/anarchord/issues/37)).
- ~~DMs abertas sem limites ou tratando amigos unilaterais como amigos mútuos~~: Firewall Assimétrico de DMs (`DmFirewall` / `DmPolicyConfig` em `config.json`) separa limites de amigos e desconhecidos, aplica bloqueio progressivo (`1m → 5m → 30m → 24h`) e envia um único aviso de cortesia E2EE ([#36](https://github.com/VictorGerin/anarchord/issues/36), [#48](https://github.com/VictorGerin/anarchord/issues/48)).
- ~~Download interrompido falhando ao retomar após reinício do app~~: Retomada resiliente com re-descoberta automática de provedores na DHT ([#68](https://github.com/VictorGerin/anarchord/issues/68)).
- ~~Arquivo baixado e excluído do disco travando novo download~~: Notificador de sistema de arquivos via `notify` monitora exclusões e libera novo download ([#64](https://github.com/VictorGerin/anarchord/issues/64)).
- ~~TUI com digitação propensa a erros de CIDs longos~~: Autocomplete em `/get` e popup clicável em `/files` ([#63](https://github.com/VictorGerin/anarchord/issues/63)).
- ~~Mensagens exibidas fora de ordem cronológica na TUI~~: Ordenação estrita pelo timestamp de envio do autor ([#62](https://github.com/VictorGerin/anarchord/issues/62)).
- ~~Congelamento do terminal ao fechar p2p-cli~~: Parada assíncrona com cleanup e cancelamento seguro de tasks ([#41](https://github.com/VictorGerin/anarchord/issues/41)).
- ~~Mensagens longas sem quebra de linha na TUI~~: Word wrapping adaptativo ([#31](https://github.com/VictorGerin/anarchord/issues/31)).

## 🟠 Funcionamento e desempenho

| Problema | Página |
|---|---|
| Enxame: a oferta só chega a quem está na sala na hora; quem entra depois não vê o arquivo. [#5](https://github.com/VictorGerin/anarchord/issues/5) | [Arquivos](Transferencia-de-Arquivos#limitações) |
| Enxame: os arquivos param de ser compartilhados ao fechar o app e não voltam ao reabrir (só os downloads pela metade são retomados). [#6](https://github.com/VictorGerin/anarchord/issues/6) | [Arquivos](Transferencia-de-Arquivos#limitações) |
| Download travado em 0% quando o arquivo foi descompartilhado pelo publicador original. [#67](https://github.com/VictorGerin/anarchord/issues/67) | [Arquivos](Transferencia-de-Arquivos#limitações) |
| Limitação de taxa de banda (rate limiting) para upload e download de arquivos e tráfego geral. [#65](https://github.com/VictorGerin/anarchord/issues/65) | [Arquivos](Transferencia-de-Arquivos) |
| Se um nó cai e volta **antes** de a conexão antiga expirar no outro lado, o gossipsub do outro lado não reenvia as inscrições na conexão nova. [#7](https://github.com/VictorGerin/anarchord/issues/7) | [Laboratório](Laboratorio-de-Testes#o-que-o-laboratório-já-encontrou) |
| Troca de pares num tópico global: cada anúncio chega a todos os nós. [#8](https://github.com/VictorGerin/anarchord/issues/8) | [Descoberta](Descoberta-e-NAT#troca-de-pares) |
| Áudio: o formato do dispositivo pode não ser mono 48 kHz; sem mixagem entre falantes; fila de reprodução O(n). [#14](https://github.com/VictorGerin/anarchord/issues/14) | [Voz](Voz#limitações-conhecidas) |
| Encoder por software limita 1080p a ~19 FPS e conteúdo pesado a ~10–15 FPS. [#15](https://github.com/VictorGerin/anarchord/issues/15) | [Benchmarks](Benchmarks) |
| Servidores: a cadeia de um servidor só chega se algum membro estiver online; a DHT acha membros, mas não guarda a cadeia. [#11](https://github.com/VictorGerin/anarchord/issues/11) | [Servidores](Servidores-e-Moderacao#rede) |
| Servidores: todos os membros que veem alguém entrar no tópico reenviam a cadeia. [#12](https://github.com/VictorGerin/anarchord/issues/12) | [Servidores](Servidores-e-Moderacao#rede) |
| Servidores: se o dono ficar fora a janela de renovação inteira, todos os certificados expiram. [#13](https://github.com/VictorGerin/anarchord/issues/13) | [Servidores](Servidores-e-Moderacao#certificados-de-moderador) |

## 🟡 Estrutura e manutenção

| Problema | Página |
|---|---|
| O loop do core não é `Send` (fluxos de áudio do sistema): roda na tarefa principal da interface ou numa `LocalSet`. [#17](https://github.com/VictorGerin/anarchord/issues/17) | [Arquitetura](Arquitetura#a-api-do-core) |
| O laboratório roda localmente; ainda não há CI. [#18](https://github.com/VictorGerin/anarchord/issues/18) | [Laboratório](Laboratorio-de-Testes) |

## Roadmap

**Concluído**
- **Fase 1:** identidade, transportes, descoberta (mDNS, DHT, trackers), porta compartilhada, relay e AutoNAT.
- **Fase 2:** chat em canais com presença e assinatura verificada; TUI com menus, histórico, Tab e cliques no cabeçalho.
- **Fase 3:** voz com Opus, VAD e jitter buffer.
- **Fase 4:** compartilhamento de tela H.264 (~28 FPS em 720p), módulo de tela multiplataforma no core.
- **Servidores:** espaços (Lobby e servidores), cadeia de configuração assinada, certificados com níveis e renovação automática, bans com prazo, allow-list, convites, grupo cifrado MLS.
- **Arquivos:** enxame com CID no formato do IPFS, pedaços direto entre pares, cifragem por pedaço em servidores, retomada, provedores na DHT.
- **Core como biblioteca:** loop de eventos no core com `CoreCommand`/`CoreEvent` tipados. CLI e `anarchord-agent` são só interfaces.
- **Formato binário:** envelope com o tipo no byte, postcard e assinaturas canônicas.
- **Laboratório de testes distribuídos:** contêineres atrás de NATs reais, rede isolada com relay, raiz de DHT e tracker próprios.
- **Descoberta econômica:** buscas na DHT com intervalo adaptativo (30 s até 10 min), servidores com membro online buscados raramente, troca de pares entre nós Anarchord.
- **Amigos e presença (`#34`, `#35`):** lista de amigos persistida em `identity.json`, painel `Amigos [online/total]` na TUI, menus de contexto e comandos `/friends`, `/friend add`, `/friend remove`.
- **Mensagens diretas 1:1 E2EE com Forward Secrecy (`#36`):** criptografia `X25519` + `HKDF-SHA256` + `ChaCha20-Poly1305` com chaves de sessão efêmeras renegociadas por conversa, espaço `@Amigo` na TUI e comandos `/dm` e `/dm open`.
- **Mailbox Offline via Guardiões Amigos (`#37`):** entrega store-and-forward descentralizada com envelopes `Sign-then-Seal`, delegação orientada a eventos e deduplicação persistente com `ReceiptAck` em `mailbox.json`.
- **Sistema de configuração agnóstico ao SO (`#38`):** `config.json` e comandos `/config` / `/config set`.
- **Firewall Assimétrico de DMs (`#48` para DMs):** políticas separadas para amigos e desconhecidos, bloqueio progressivo e aviso cortesia.
- **Sniffer de pacotes brutos (`sniffer.rs`):** dissecação em tempo real dos pacotes na rede no laboratório.
- **Versionamento do Protocolo e Negociação de Capacidades (`#51`, `#61`):** motor de protocolo versionado (`v1..=v2`) com modelo interno único, Identify (`ProtocolCapabilities`) e compatibilidade futura.
- **Particionamento de Enxame e Resiliência de Downloads (`#66`, `#68`, `#64`, `#63`, `#62`):** tópicos dedicados `anarchord/file/<cid>`, retomada resiliente de downloads interrompidos, detecção via `notify`, autocomplete e ordenação cronológica na TUI.

---

### Marcos Planejados (Milestones)

#### **v0.2 Core, Amizades e Arquivos** ⏳ *(Marco Atual)*
*Foco: Estabilidade das comunicações 1:1, separação e rotação de chaves, pedidos de amizade mútuos e robustez do enxame de arquivos.*
- [x] Motor de protocolo versionado com negociação de versões e capacidades ([#51](https://github.com/VictorGerin/anarchord/issues/51), [#61](https://github.com/VictorGerin/anarchord/issues/61))
- [x] Isolamento de tráfego de arquivos em tópicos Gossipsub dedicados ([#66](https://github.com/VictorGerin/anarchord/issues/66))
- [x] Retomada de download interrompido após reinício do nó ([#68](https://github.com/VictorGerin/anarchord/issues/68))
- [x] Re-download de arquivos deletados com detecção de SO via notify ([#64](https://github.com/VictorGerin/anarchord/issues/64))
- [ ] Separação de chaves de identidade (assinatura Ed25519) e criptografia (X25519) com suporte a rotação ([#69](https://github.com/VictorGerin/anarchord/issues/69))
- [ ] Protocolo de pedido mútuo de amizade (*Friend Request*) com estados e guardiões offline ([#70](https://github.com/VictorGerin/anarchord/issues/70))
- [ ] Retenção de pedidos de amizade na Outbox sob bloqueio de Firewall e resolução mútua ([#73](https://github.com/VictorGerin/anarchord/issues/73))
- [ ] Otimização da Mailbox (Base64 para campos binários) e expurgo de mensagens entregues/antigas ([#71](https://github.com/VictorGerin/anarchord/issues/71))
- [ ] Proteção de metadados da Mailbox: mover campo `topic` da casca pública para o payload cifrado ([#72](https://github.com/VictorGerin/anarchord/issues/72))
- [ ] Tratar falha de download quando o arquivo foi descompartilhado (evitar 0% travado) ([#67](https://github.com/VictorGerin/anarchord/issues/67))
- [x] Configuração de limitação de taxa de banda (*rate limiting*) para upload/download ([#65](https://github.com/VictorGerin/anarchord/issues/65))
- [ ] Ícone 🔐 na TUI para indicar espaço cifrado ([#16](https://github.com/VictorGerin/anarchord/issues/16))
- [ ] Limpeza de ruído de logs de Hole Punching na aba Sistema ([#40](https://github.com/VictorGerin/anarchord/issues/40)) e correções no visualizador de tela ([#28](https://github.com/VictorGerin/anarchord/issues/28), [#29](https://github.com/VictorGerin/anarchord/issues/29))

#### **v0.3 Servidores e Moderação**
*Foco: Autonomia do MLS sem dependência do dono online, convites soberanos e consolidação de cadeia.*
- [ ] Moderadores certificados podem admitir e remover membros do grupo MLS ([#42](https://github.com/VictorGerin/anarchord/issues/42))
- [ ] Convite assinado pelo dono ou moderador, com validade e destinatário ([#43](https://github.com/VictorGerin/anarchord/issues/43), [#44](https://github.com/VictorGerin/anarchord/issues/44), [#50](https://github.com/VictorGerin/anarchord/issues/50))
- [ ] Endurecer a criptografia dos servidores: chaves em disco protegidas com chaveiro do SO/Argon2 ([#45](https://github.com/VictorGerin/anarchord/issues/45))
- [ ] Consolidação (compactação) da cadeia do servidor ([#52](https://github.com/VictorGerin/anarchord/issues/52))
- [ ] Escala do MLS e do tópico de controle ([#53](https://github.com/VictorGerin/anarchord/issues/53), [#58](https://github.com/VictorGerin/anarchord/issues/58))
- [ ] Descoberta de servidores via diretório aberto e tags ([#60](https://github.com/VictorGerin/anarchord/issues/60))
- [ ] Revisão de vazamento de metadados em tópicos e DHT ([#47](https://github.com/VictorGerin/anarchord/issues/47))

#### **v0.4 Histórico de Canais e Presença**
*Foco: Experiência contínua de salas públicas e privadas e eficiência de rede.*
- [x] Mensagens Diretas Privadas (DM 1:1) com chave efêmera ([#36](https://github.com/VictorGerin/anarchord/issues/36))
- [x] Mensagens Offline via Guardiões Amigos ([#37](https://github.com/VictorGerin/anarchord/issues/37), [#38](https://github.com/VictorGerin/anarchord/issues/38))
- [ ] Sincronização cooperativa de histórico de canais de servidor para membros offline ([#39](https://github.com/VictorGerin/anarchord/issues/39), [#26](https://github.com/VictorGerin/anarchord/issues/26))
- [ ] Criptografia por canal: grupo MLS efêmero com líder eleito ([#46](https://github.com/VictorGerin/anarchord/issues/46))
- [ ] Presença na sala por entrada e saída sem polling ([#55](https://github.com/VictorGerin/anarchord/issues/55))
- [ ] Validar inscrições de tópicos apenas para salas ativas ([#56](https://github.com/VictorGerin/anarchord/issues/56))

#### **v0.5 Distribuição, Release e Clientes**
*Foco: Automação de CI/CD, binários verificáveis, empacotamento desktop moderno e clientes mobile.*
- [ ] Assinatura e verificação de autenticidade dos binários / Auto-Update ([#49](https://github.com/VictorGerin/anarchord/issues/49))
- [ ] Automação de versionamento SemVer pelo Git (`release.py`, `build.rs`) ([#19](https://github.com/VictorGerin/anarchord/issues/19))
- [ ] Laboratório de testes rodando no CI (GitHub Actions) ([#18](https://github.com/VictorGerin/anarchord/issues/18)) e métricas de desempenho ([#57](https://github.com/VictorGerin/anarchord/issues/57))
- [ ] Protocolo de mídia com repassadores voluntários para grandes salas de voz/tela ([#54](https://github.com/VictorGerin/anarchord/issues/54))
- [ ] Nós leves para consumo reduzido de banda e bateria ([#59](https://github.com/VictorGerin/anarchord/issues/59)) e aplicativos mobile ([#27](https://github.com/VictorGerin/anarchord/issues/27))
- [ ] Interface Gráfica desktop moderna com **Tauri** ([#25](https://github.com/VictorGerin/anarchord/issues/25))

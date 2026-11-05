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

### Corrigidos recentemente
- ~~Arquivos num tópico global~~: enxame de arquivos. A sala só recebe ofertas pequenas, e os pedaços vão direto entre dois pares, de quem tem para quem pediu.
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

## 🟠 Funcionamento e desempenho

| Problema | Página |
|---|---|
| Enxame: a oferta só chega a quem está na sala na hora; quem entra depois não vê o arquivo. [#5](https://github.com/VictorGerin/anarchord/issues/5) | [Arquivos](Transferencia-de-Arquivos#limitações) |
| Enxame: os arquivos param de ser compartilhados ao fechar o app e não voltam ao reabrir (só os downloads pela metade são retomados). [#6](https://github.com/VictorGerin/anarchord/issues/6) | [Arquivos](Transferencia-de-Arquivos#limitações) |
| Se um nó cai e volta **antes** de a conexão antiga expirar no outro lado, o gossipsub do outro lado não reenvia as inscrições na conexão nova (só faz isso na primeira conexão com um par). Até a conexão antiga expirar, mensagens de sala daquele par não chegam ao que voltou. Limitação do libp2p, encontrada no laboratório. [#7](https://github.com/VictorGerin/anarchord/issues/7) | [Laboratório](Laboratorio-de-Testes#o-que-o-laboratório-já-encontrou) |
| Troca de pares num tópico global: cada anúncio chega a todos os nós. Serve bem a uma rede pequena; com milhares de nós, o ideal é trocar só com os vizinhos diretos (request-response) ou ter uma DHT própria. [#8](https://github.com/VictorGerin/anarchord/issues/8) | [Descoberta](Descoberta-e-NAT#troca-de-pares) |
| Áudio: o formato do dispositivo pode não ser mono 48 kHz; sem mixagem entre falantes; fila de reprodução O(n). [#14](https://github.com/VictorGerin/anarchord/issues/14) | [Voz](Voz#limitações-conhecidas) |
| Encoder por software limita 1080p a ~19 FPS e conteúdo pesado a ~10–15 FPS. [#15](https://github.com/VictorGerin/anarchord/issues/15) | [Benchmarks](Benchmarks) |
| Hole punching validado no laboratório (NAT cone, via QUIC), mas ainda não entre duas redes domésticas reais. Por TCP não acontece (sem reuso de porta). [#10](https://github.com/VictorGerin/anarchord/issues/10) | [NAT](Descoberta-e-NAT#nat-autonat-relay-e-hole-punching) |
| Servidores: a cadeia de um servidor só chega se algum membro estiver online; a DHT acha membros, mas não guarda a cadeia. [#11](https://github.com/VictorGerin/anarchord/issues/11) | [Servidores](Servidores-e-Moderacao#rede) |
| Servidores: todos os membros que veem alguém entrar no tópico reenviam a cadeia (limitado a 1 vez a cada 2 s por servidor). Com muitos membros, isso gera tráfego repetido. [#12](https://github.com/VictorGerin/anarchord/issues/12) | [Servidores](Servidores-e-Moderacao#rede) |
| Servidores: se o dono ficar fora a janela de renovação inteira, todos os certificados expiram. É seguro, mas tira os moderadores. [#13](https://github.com/VictorGerin/anarchord/issues/13) | [Servidores](Servidores-e-Moderacao#certificados-de-moderador) |

## 🟡 Estrutura e manutenção

| Problema | Página |
|---|---|
| O loop do core não é `Send` (fluxos de áudio do sistema): roda na tarefa principal da interface ou numa `LocalSet`. [#17](https://github.com/VictorGerin/anarchord/issues/17) | [Arquitetura](Arquitetura#a-api-do-core) |
| O laboratório roda localmente; ainda não há CI. A imagem e os scripts já permitem rodar num runner com Docker. [#18](https://github.com/VictorGerin/anarchord/issues/18) | [Laboratório](Laboratorio-de-Testes) |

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
- **Mailbox Offline via Guardiões Amigos (`#37`):** entrega store-and-forward descentralizada com envelopes `Sign-then-Seal` (assinatura interna Ed25519 + cifra externa para o destinatário + assinatura do envelope), negociação soberana de TTL (`StoreAccepted` / `StoreRejected`), delegação 100% orientada a eventos (`delegated_guardians`) e deduplicação persistente com `ReceiptAck` em `mailbox.json`.
- **Sistema de configuração agnóstico ao SO (`#38`):** `config.json` e comandos `/config` / `/config set` para cotas de armazenamento de guardião, TTLs e políticas de DM.
- **Firewall Assimétrico de DMs (`#48` para DMs):** políticas separadas para amigos e desconhecidos (taxa por minuto, tamanho máximo, retenção offline), bloqueio progressivo (`1m → 5m → 30m → 24h`), aviso único de cortesia cifrado (`BlockNotice`) e comandos `/firewall` / `/firewall unblock`.
- **Sniffer de pacotes brutos no laboratório (`sniffer.rs`):** dissecação em tempo real dos pacotes na rede (`packets.jsonl` / `packets.log`), expondo chaves Ed25519/X25519, nonces, ciphertexts, `signing_bytes_hex`, `signature_hex` e `signature_valid` em 15 cenários automatizados do `anarlab`.
- **Versionamento do Protocolo e Negociação de Capacidades (`#51`, `#61`):** motor de protocolo versionado (`v1..=v2`) com modelo interno único, negociação de versão e capacidades via Identify (`ProtocolCapabilities`), seleção automática da menor versão comum por sala Gossipsub (`N` e `N-1`), suporte a `/anarchord/files/2` e `/1` via multistream-select, `Incoming::Unknown` para compatibilidade futura (Forward Compatibility), proteção contra downgrade e aviso único na TUI para pares incompatíveis (`CoreEvent::PeerIncompatible`).

**Próximos passos sugeridos**
1. **Chaves privadas protegidas no disco** ([#45](https://github.com/VictorGerin/anarchord/issues/45)): senha com Argon2, ou o chaveiro do sistema.
2. **Enxame** ([#5](https://github.com/VictorGerin/anarchord/issues/5), [#6](https://github.com/VictorGerin/anarchord/issues/6)):
   - guardar as ofertas recentes da sala e reenviá-las a quem entra;
   - voltar a compartilhar ao reabrir o app.
3. **Moderadores administrando o grupo MLS** ([#42](https://github.com/VictorGerin/anarchord/issues/42)): admitir e remover sem o dono online, com os Commits ordenados pela cadeia.
4. **Ícone 🔐 na TUI** ([#16](https://github.com/VictorGerin/anarchord/issues/16)): indicar quando o espaço atual está cifrado e a chave já chegou.
5. **Encoder H.264 por hardware** ([#15](https://github.com/VictorGerin/anarchord/issues/15)): em cada plataforma, com openh264 como fallback.
6. **Chave raiz do servidor offline** ([#4](https://github.com/VictorGerin/anarchord/issues/4)): ela certifica uma chave de administração do dia a dia (o modelo de certificados já permite).
7. **Laboratório no CI** ([#18](https://github.com/VictorGerin/anarchord/issues/18)): GitHub Actions.
8. **DHT própria do Anarchord** ([#9](https://github.com/VictorGerin/anarchord/issues/9)): Kademlia com nome de protocolo próprio, só com nós Anarchord. Bem menos conexões que a Amino; exige nós raiz da comunidade enquanto a rede for pequena.
9. **Versionamento pelo Git** ([#19](https://github.com/VictorGerin/anarchord/issues/19)):
   - **Tags SemVer** (`v0.2.0`) como fonte da verdade; a versão de cada build sai de `git describe --tags --dirty` (ex.: `v0.2.0-5-g719bfa0-dirty`). Primeira tag: `v0.1.0`.
   - **`build.rs` no core** expõe `anarchord::VERSION`, com a versão do `Cargo.toml` como reserva quando não houver Git (ex.: tarball).
   - **Onde aparece:** `--version` no CLI e no agente, aba Sistema da TUI, evento `Started` (o `events.log` do laboratório registra qual versão rodou).
   - **`release.py X.Y.Z`:** atualiza os três `Cargo.toml`, faz o commit e cria a tag.
   - **Depois:** versão no `agent_version` do Identify (avisar "este par usa uma versão mais nova", sem deixar de entender nós antigos) e GitHub Action que compila e publica os binários a cada tag `v*`.
   - **Versão do app ≠ versão do protocolo:** o protocolo (`wire::VERSION`, `/anarchord/files/1`, `peers/v1`) só muda quando quebra a compatibilidade na rede, e continua sendo decisão manual no código.
10. **Novos cenários do [laboratório](Laboratorio-de-Testes)** (ordem sugerida: relay cai no meio → cone × simétrico → reconexão rápida e oferta para quem entra depois → muitos nós):
   - **Limitações conhecidas** [#20](https://github.com/VictorGerin/anarchord/issues/20) (o cenário documenta o comportamento atual e acusa quando mudar):
     - *Reconexão rápida:* o nó cai e volta antes de o outro lado perceber; medir quanto tempo as mensagens de sala ficam sem chegar. Base para corrigir (ex.: reinscrever no tópico ao ver par novo).
     - *Oferta para quem entra depois:* Bob entra na sala depois do `/share` da Alice. Falha até o reenvio de ofertas existir.
     - *Servidor sem o dono:* membros online, dono fora, alguém novo entra com convite. Mostra até onde o servidor funciona sem o dono (o MLS deve travar a entrada).
   - **Falhas de infraestrutura:** [#21](https://github.com/VictorGerin/anarchord/issues/21)
     - *Relay cai no meio* de uma transferência atrás de NAT simétrico; volta (ou um segundo relay assume) e o arquivo termina.
     - *Redundância:* dois relays e dois nós raiz, um deles fora desde o início.
     - *NAT muda de IP/porta* no meio da sessão (roteador reinicia, celular troca de rede).
     - *Partição:* LANs separadas por um tempo e reunidas; chat e enxame devem voltar sozinhos.
   - **Combinações de NAT:** [#22](https://github.com/VictorGerin/anarchord/issues/22)
     - *Cone × simétrico:* hole punching ou relay, os dois resultados são aceitos.
     - *NAT duplo (CGNAT):* LAN atrás de dois roteadores (exige um nível a mais de rede no lab).
     - *Mesma LAN atrás do mesmo NAT:* conexão direta pela LAN, sem relay (hairpin).
   - **Escala e carga:** [#23](https://github.com/VictorGerin/anarchord/issues/23)
     - *Muitos nós:* 15–20 agentes em 4–5 LANs no mesmo chat e baixando o mesmo arquivo. Mede propagação do gossipsub, reenvio repetido da cadeia do servidor e se o publicador manda bem menos que N cópias.
     - *Arquivo grande* (~500 MB–1 GB) pelo relay: limites do circuito e uso de memória.
     - *Voz com 4 falando ao mesmo tempo*, com perda.
   - **Adversários** [#24](https://github.com/VictorGerin/anarchord/issues/24) (exigem um modo de teste no agente com comandos de mau comportamento, atrás de uma feature de compilação):
     - *Semeador malicioso:* pedaços corrompidos; confere as 3 faltas e o desvio para outros pares.
     - *Banido tentando voltar:* mesmo nick, identidade nova sem convite, convite antigo.
     - *Sybil na DHT:* muitos PeerIds falsos na chave do servidor; quem entra ainda acha os membros reais?

**Fase 5 (planejada)**
- GUI desktop com Tauri usando o core. [#25](https://github.com/VictorGerin/anarchord/issues/25)
- Histórico de mensagens offline (SQLite ou CRDT). [#26](https://github.com/VictorGerin/anarchord/issues/26)
- Apps mobile (a captura de tela já tem o caminho `external` para Android/iOS). [#27](https://github.com/VictorGerin/anarchord/issues/27)

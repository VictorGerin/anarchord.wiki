# Limitações conhecidas e roadmap

[← Home](Home)

Lista honesta do que ainda não funciona bem, agrupada por gravidade. Cada item aponta para a página com o contexto.

## 🔴 Segurança

| Problema | Onde | Página |
|---|---|---|
| Nome do arquivo recebido usado sem sanitização: pode gravar fora de `downloads/`. Com o aceite automático do daemon, qualquer par grava arquivos na máquina do daemon. | `main.rs` | [Arquivos](Transferencia-de-Arquivos#limitações-e-riscos) |
| Arquivos trafegam num tópico global (todo nó recebe tudo de todos), e a tela do **Lobby** também. Em servidores, a tela tem tópico próprio e é cifrada. | `main.rs` | [Rede](Rede#tópicos) |
| Entrar e ser removido do grupo cifrado de um servidor depende do dono online. Até a remoção, o banido é só ignorado (ainda decifra). | `community/e2ee.rs` | [Servidores](Servidores-e-Moderacao#criptografia-de-ponta-a-ponta-mls) |
| Ofertas de arquivo sem limite de tamanho; o arquivo inteiro fica em memória. | `file_transfer.rs` | [Arquivos](Transferencia-de-Arquivos#limitações-e-riscos) |
| Chaves privadas (identidade e chave do servidor) em texto puro no disco. | `identity.rs`, `community/` | [Identidade](Identidade#arquivo-de-identidade) |

### Corrigidos recentemente
- ~~Assinatura do chat não verificada / personificação~~: agora `ChatMessage::verify` exige assinatura válida e que o autor seja quem publicou.
- ~~Gossipsub `Permissive`~~: agora `Strict`.
- ~~Moderador revogado mantendo efeito com datas falsas~~: a cadeia ordena por posição, não por data.
- ~~Servidor fechado legível por quem está fora~~ e ~~banido continuando a falar na voz e na tela~~: conteúdo de servidor cifrado com MLS, e o banido é removido do grupo.

## 🟠 Funcionamento e desempenho

| Problema | Página |
|---|---|
| Envio de arquivo bloqueia o loop principal (pausa de 20 ms por bloco dentro do loop). | [Arquivos](Transferencia-de-Arquivos#limitações-e-riscos) |
| O cliente de tracker usa socket UDP bloqueante dentro de uma tarefa tokio (até 3 s por tracker). | [Descoberta](Descoberta-e-NAT#trackers-bittorrent-bep-15) |
| Áudio: o formato do dispositivo pode não ser mono 48 kHz; sem mixagem entre falantes; fila de reprodução O(n). | [Voz](Voz#limitações-conhecidas) |
| JSON para dados binários: ~3,5x mais banda em vídeo, ~4x em arquivos. | [Rede](Rede#mensagens-de-aplicação) |
| O tipo da mensagem é descoberto tentando desserializar em sequência; só o tópico de servidor é identificado pelo tópico. | [Arquitetura](Arquitetura#o-caminho-de-uma-mensagem-de-chat) |
| Encoder por software limita 1080p a ~19 FPS e conteúdo pesado a ~10–15 FPS. | [Benchmarks](Benchmarks) |
| Hole punching (DCUtR) ainda não validado entre duas redes reais. | [NAT](Descoberta-e-NAT#nat-autonat-relay-e-hole-punching) |
| Servidores: a cadeia de um servidor só chega se algum membro estiver online; a DHT acha membros, mas não guarda a cadeia. | [Servidores](Servidores-e-Moderacao#rede) |
| Servidores: todos os membros que veem alguém entrar no tópico reenviam a cadeia (limitado a 1 vez a cada 2 s por servidor). Com muitos membros, isso gera tráfego repetido. | [Servidores](Servidores-e-Moderacao#rede) |
| Servidores: se o dono ficar fora a janela de renovação inteira, todos os certificados expiram. É seguro, mas tira os moderadores. | [Servidores](Servidores-e-Moderacao#certificados-de-moderador) |

## 🟡 Estrutura e manutenção

| Problema | Página |
|---|---|
| O loop de eventos (~2400 linhas em `main.rs`) fica no CLI; a GUI futura teria que reimplementá-lo. `CoreCommand`/`CoreEvent` existem em `api.rs`, mas não são usados. | [Arquitetura](Arquitetura) |
| As redes "NAT" do teste Docker não fazem NAT de verdade. | [Testes](Testes#e2e-com-docker) |
| Assinaturas usam `serde_json` sobre structs Rust. Funciona entre nós desta implementação, mas outra implementação precisaria de uma forma canônica dos bytes. | [Servidores](Servidores-e-Moderacao) |

## Roadmap

**Concluído**
- Fase 1: identidade, transportes, descoberta (mDNS, DHT, trackers), porta compartilhada, relay e AutoNAT
- Fase 2: chat em canais com presença e assinatura verificada, TUI com menus/histórico/Tab, transferência de arquivos
- Fase 3: voz com Opus, VAD e jitter buffer
- Fase 4: compartilhamento de tela H.264 (~28 FPS em 720p), módulo de tela multiplataforma no core
- Servidores: espaços (Lobby e servidores), cadeia de configuração assinada, certificados com níveis e renovação automática, bans com prazo, allow-list, convites

**Próximos passos sugeridos**
1. Sanitizar nomes de arquivo recebidos e rever o aceite automático do daemon.
2. Permitir que moderadores administrem o grupo MLS (admitir e remover sem o dono online), com os Commits ordenados pela cadeia.
3. Indicar na TUI (🔐) quando o espaço atual está cifrado e a chave já chegou.
4. Levar o loop de eventos para o core, atrás de `CoreCommand`/`CoreEvent`, deixando o CLI só como interface.
5. Formato binário (bincode/CBOR) e canônico para mensagens e assinaturas, com o tipo definido pelo tópico.
6. Transferência de arquivos por stream direto (request-response do libp2p), fora do loop principal.
7. Encoder H.264 por hardware em cada plataforma, com openh264 como fallback.
8. Chave raiz do servidor offline, que certifica uma chave de administração do dia a dia (o modelo de certificados já permite).

**Fase 5 (planejada)**
- GUI desktop com Tauri usando o core
- Histórico de mensagens offline (SQLite ou CRDT)
- Apps mobile (a captura de tela já tem o caminho `external` para Android/iOS)

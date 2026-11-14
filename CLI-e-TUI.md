# CLI e TUI

[← Home](Home) · Código: [`main.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/main.rs), [`render.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/render.rs), [`ui/`](https://github.com/VictorGerin/anarchord/tree/main/crates/p2p-cli/src/ui), [`spaces.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/spaces.rs)

## Argumentos

| Argumento | Padrão | Descrição |
|---|---|---|
| `-n`, `--nick <nick>` | `Peer` | Nick exibido (salvo na identidade) |
| `-p`, `--port <porta>` | `0` | Porta TCP+QUIC. `0` escolhe uma livre nos dois protocolos |
| `--identity-file <arquivo>` | `identity.json` | Arquivo da [identidade](Identidade). Ao lado dele ficam `<nome>.servers/` (servidores), `<nome>.mailbox.json` (envelopes/ACKs offline) e `<nome>.history` (histórico da barra de entrada) |
| `--config <arquivo>` | `<identity>.config.json` | Arquivo de configuração do nó (`NodeConfig`: cotas de guardião, TTLs e limites do firewall de DMs) |
| `--connect <multiaddr>` | — | Conecta direto a um endereço ao iniciar |
| `--channel <canal>` | `geral` | Canal inicial no Lobby |
| `--auto-voice <sala>` | — | Entra numa sala de voz do Lobby ao iniciar |
| `--no-auto-bootstrap` | desligado | Desliga a DHT e os trackers (só mDNS e `--connect`) |
| `--log-file <arquivo>` | — | Grava logs `DEBUG` (tracing) no arquivo |

O `p2p-cli` é só para pessoas. Para bots, servidores e testes, use o [`anarchord-agent`](#anarchord-agent-nó-sem-interface).

## Como o CLI usa o core

O CLI não tem lógica de rede: ele sobe o core (`Core::start`), e uma ponte (`bridge`) liga a TUI a ele.
- O texto digitado vira `CoreCommand`, via `parse_user_input`.
- Os `CoreEvent` viram atualizações de tela e linhas de texto, via `render.rs`.
- O core roda na tarefa principal e a TUI numa tarefa separada.

## A TUI

```
┌ Anarchord Core v0.1.0 ──────────────────────────────────────────────────────────┐
│ ⚡ ANARCHORD P2P | Usuário: Alice | Chave: 587f3bae... | 🏰 Rust Guild #geral | 🎙️ │
└─────────────────────────────────────────────────────────────────────────────────┘
┌ Chat #geral ──────────────────────────────────┐┌ Canais · 🏰 Rust Guild ────────┐
│ ⚙️  📜 'Rust Guild' sincronizado (bloco 3).    ││ ▶ # geral                      │
│ [#geral] Bob: olá!                            ││   # jogos                      │
│                                               ││   🔊 voz                       │
│          ┌ Menu ───────────────────────┐      │└────────────────────────────────┘
│          │ › 🏰 Criar servidor…        │      │┌ Membros #geral [Swarm: 1] ─────┐
│          │   📨 Aceitar último convite │      ││ 👤 Alice (Você)                │
│          │   🔀 Trocar de espaço ▸     │      ││ 🟢 Bob (224d73)                │
│          └ ↑↓ Enter · Esc volta ───────┘      │└────────────────────────────────┘
│                                               │┌ Sala de Voz [Desconectada] ────┐
└───────────────────────────────────────────────┘└────────────────────────────────┘
┌ Mensagem ou comando · F1 menu · Tab completa · ↑↓ histórico · PgUp/PgDn rola ───┐
│ ❯ _                                                                             │
└─────────────────────────────────────────────────────────────────────────────────┘
 📢 STATUS: ...
```

| Área | Conteúdo |
|---|---|
| Cabeçalho | Nick, início da chave, **espaço e canal atuais**, microfone. **Clique no microfone** liga/desliga; **clique no espaço** abre o menu de troca (Lobby e servidores) |
| Mensagens | Duas abas: **💬 Chat** (só conversas) e **⚙️ Sistema** (notificações do core: conexões, sincronização, convites, avisos), com contador de não lidas. F2 ou clique no nome da aba alterna |
| Canais | Canais do espaço: clique entra, botão direito abre opções. No Lobby: `/join <qualquer nome>` |
| Membros | Quem está no canal ([presença](Chat-e-Salas#presença-na-sala)). Clique abre o menu do membro |
| Sala de voz | Membros e quem está falando |
| Status | Último evento, ou as opções do Tab quando há mais de uma |

### Atalhos

| Tecla / mouse | Ação |
|---|---|
| **F1** ou **Ctrl+K** | Menu principal |
| **Clique num membro** | Menu do membro: enviar arquivo, assistir tela; num servidor, banir (1 h, 1 dia, 7 dias, permanente), desbanir, tornar/remover moderador, admitir/remover da allow-list |
| **Clique num canal** | Entra no canal (ou na sala de voz). Botão direito: opções |
| **Clique no 🎙️ do cabeçalho** | Liga/desliga o microfone |
| **Clique no espaço do cabeçalho** | Menu de troca de espaço (Lobby e servidores) |
| **↑ / ↓** | Histórico do que você digitou (salvo em disco entre sessões, 500 linhas) |
| **← → Home End Delete** | Edição com cursor |
| **Tab** | Completa comandos (`/ser` → `/server `) e nicks e canais (`/send b` → `/send Bob `) |
| **F2** ou clique no nome da aba | Alterna entre as abas Chat e Sistema |
| **PgUp / PgDn**, roda do mouse | Rola a aba aberta |
| **Esc** | Fecha menu ou diálogo (no submenu, volta); na barra de entrada, limpa |
| **1–9** | Num menu aberto, escolhe o item direto |
| **Ctrl+C** | Sai |

### Menu principal (F1)

- 🏰 Criar servidor… (pergunta o nome) · 📨 Aceitar último convite · 🔀 Trocar de espaço ▸ (Lobby e seus servidores) · 🔗 Entrar em servidor pelo id…
- **Num servidor**: convidar, criar canal de texto / sala de voz, informações, 📜 histórico de alterações, fechar/abrir, política de certificados, sair do servidor
- **No Lobby**: entrar em canal…
- Voz (entrar/sair), mutar, 📎 compartilhar arquivo na sala…, 📁 arquivos, compartilhar/parar tela, pares, dispositivos, ajuda, sair

Os menus só geram os mesmos comandos de texto da tabela abaixo. As caixas de diálogo ("Nome do novo servidor") preenchem o argumento. Assim o backend é o mesmo, digitando ou usando o menu.

## Comandos

Qualquer texto que não começa com `/` é mensagem no canal atual. **Comandos não aparecem no chat como mensagem.**

| Comando | Efeito |
|---|---|
| `/help` | Tela de ajuda com atalhos e comandos |
| `/join <canal>` · `/lobby` | Troca de canal · volta ao Lobby |
| `/peers` · `/devices` | Pares Anarchord conectados · dispositivos de áudio |
| `/voice join <sala>` · `/voice leave` · `/mute` | Voz |
| `/share <arquivo>` · `/send <par> <arquivo>` · `/get <id>` · `/reject <id>` · `/files` · `/unshare <id>` | [Arquivos](Transferencia-de-Arquivos#comandos) (`/accept` é sinônimo de `/get`) |
| `/screen list` · `/screen start [monitor] [qualidade]` · `/screen stop` · `/screen watch <par>` | Tela |
| `/server ...` | Servidores, moderação e allow-list; lista completa em [Servidores](Servidores-e-Moderacao#comandos) |
| `/friends` · `/friend add <par> [apelido]` · `/friend remove <par>` | Lista de amigos (`identity.json`), presença online/offline e guardiões offline |
| `/dm <par> <texto> [--ttl <duração>]` · `/dm open <par>` | Envia mensagem direta 1:1 E2EE ou abre o espaço `@Amigo` na TUI |
| `/config` · `/config set <chave> <valor>` | Exibe ou altera configurações do nó (`config.json`: cotas de mailbox, TTLs, limites de DM e banda: `max_download_rate`, `max_upload_rate`, `max_global_rate` em KB/s, `0`/`ilimite` para ilimitado; também nos 3 itens individuais do menu Config da TUI) |
| `/firewall` · `/firewall unblock <par>` | Mostra políticas/bloqueios do Firewall Assimétrico de DMs ou desbloqueia um par |
| `/quit` | Encerra o nó (avisa os trackers) |

## Como a TUI é testável

- O teclado e o mouse são tratados por `TerminalUi::handle_key` e `handle_mouse`, que **devolvem ações** em vez de enviá-las. Os eventos da rede passam por `handle_event`.
- Os testes chamam esses métodos e renderizam a interface num terminal virtual (`TestBackend`), verificando o texto da tela.
- `ui/editor.rs` (barra de entrada) e `ui/menu.rs` (menus como dados) têm testes próprios.

- A ponte também é testada com **dois cores reais**: uma TUI de mentira digita `/share`, a oferta aparece para o outro, ele digita `/get <id>`, e o teste confere a barra de progresso, o arquivo em disco, `/files`, `/unshare` e `/reject`.

Ver [Testes](Testes#tui).

## anarchord-agent (nó sem interface)

[`crates/p2p-agent`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-agent/src/main.rs) é um binário à parte, que usa o core como biblioteca, igual à TUI. Ele substitui o antigo `--daemon` do CLI.

```bash
anarchord-agent --nick Radio --data-dir radio --auto-voice geral --synth-audio --synth-video
echo '{"JoinChannel":"geral"}' | anarchord-agent --nick Bot --isolated --bootstrap /ip4/10.0.0.5/tcp/4001/p2p/12D3...
```

**Protocolo:** uma mensagem JSON por linha.
- **stdin:** `CoreCommand`, por exemplo `{"SendMessage":"oi"}`, `{"Server":{"Create":"Guilda"}}`, `{"GetFile":"bafkreia"}`, `"ListPeers"`. O fim do stdin encerra o nó.
- **stdout:** `CoreEvent`, por exemplo `{"File":{"Completed":{...}}}` ou `{"Network":{"Connected":{"peer_id":"...","relayed":false,...}}}`.
- **stderr:** logs (`RUST_LOG`).

| Argumento | Descrição |
|---|---|
| `--nick`, `--data-dir`, `--port`, `--channel` | Identidade, servidores e downloads ficam em `--data-dir` |
| `--bootstrap <multiaddr>` (repetível) | Bootstrap da DHT |
| `--tracker <host:porta>` (repetível) | Tracker BitTorrent UDP |
| `--connect <multiaddr>` | Disca ao iniciar |
| `--isolated` | Não usa os bootstraps do IPFS nem os trackers públicos embutidos: só o que for informado |
| `--no-discovery` · `--no-mdns` | Desliga DHT e trackers · desliga mDNS |
| `--relay-server` | Atende como relay (nó público) |
| `--lab` | Rede de laboratório: IPs privados valem como públicos e o AutoNAT é rápido |
| `--audio` · `--synth-audio` · `--synth-video` · `--auto-voice <sala>` | Áudio do sistema · melodia sintética · vídeo sintético · sala de voz ao iniciar |
| `--auto-accept` | Baixa todo arquivo oferecido e assiste toda tela anunciada |

É o que o [laboratório de testes](Laboratorio-de-Testes) usa para dirigir cada nó.

## Logs

- TUI sem `--log-file`: logs desligados, para não bagunçar a tela.
- `anarchord-agent`: logs no stderr, nível escolhido por `RUST_LOG` (padrão `warn`).
- `--log-file arquivo.log`: logs `DEBUG` do libp2p e da aplicação. Os eventos mostrados na TUI **não** vão para o log.

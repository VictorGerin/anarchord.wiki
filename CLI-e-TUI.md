# CLI e TUI

[← Home](Home) · Código: [`main.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/main.rs), [`ui/`](https://github.com/VictorGerin/anarchord/tree/main/crates/p2p-cli/src/ui), [`spaces.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/spaces.rs)

## Argumentos

| Argumento | Padrão | Descrição |
|---|---|---|
| `-n`, `--nick <nick>` | `Peer` | Nick exibido (salvo na identidade) |
| `-p`, `--port <porta>` | `0` | Porta TCP+QUIC. `0` escolhe uma livre nos dois protocolos |
| `--identity-file <arquivo>` | `identity.json` | Arquivo da [identidade](Identidade). Ao lado dele ficam `<nome>.servers/` (servidores) e `<nome>.history` (histórico da barra de entrada) |
| `--connect <multiaddr>` | — | Conecta direto a um endereço ao iniciar |
| `--channel <canal>` | `geral` | Canal inicial no Lobby |
| `--auto-voice <sala>` | — | Entra numa sala de voz do Lobby ao iniciar |
| `--daemon` | desligado | Sem TUI; eventos no stdout ([modo daemon](#modo-daemon)) |
| `--synth-audio` | desligado | Transmite uma melodia gerada na sala de voz |
| `--synth-video` | desligado | Transmite vídeo sintético 640×360 |
| `--no-auto-bootstrap` | desligado | Desliga a DHT e os trackers (só mDNS e `--connect`) |
| `--log-file <arquivo>` | — | Grava logs `DEBUG` (tracing) no arquivo |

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
| Cabeçalho | Nick, início da chave, **espaço e canal atuais**, microfone |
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
- Voz (entrar/sair), mutar, compartilhar/parar tela, pares, dispositivos, ajuda, sair

Os menus só geram os mesmos comandos de texto da tabela abaixo. As caixas de diálogo ("Nome do novo servidor") preenchem o argumento. Assim o backend é o mesmo, digitando ou usando o menu.

## Comandos

Qualquer texto que não começa com `/` é mensagem no canal atual. **Comandos não aparecem no chat como mensagem.**

| Comando | Efeito |
|---|---|
| `/help` | Tela de ajuda com atalhos e comandos |
| `/join <canal>` · `/lobby` | Troca de canal · volta ao Lobby |
| `/peers` · `/devices` | Pares Anarchord conectados · dispositivos de áudio |
| `/voice join <sala>` · `/voice leave` · `/mute` | Voz |
| `/send <par> <arquivo>` · `/accept <hash>` · `/reject <hash>` | Arquivos |
| `/screen list` · `/screen start [monitor] [qualidade]` · `/screen stop` · `/screen watch <par>` | Tela |
| `/server ...` | Servidores, moderação e allow-list; lista completa em [Servidores](Servidores-e-Moderacao#comandos) |
| `/quit` | Encerra o nó (avisa os trackers) |

## Como a TUI é testável

- O teclado e o mouse são tratados por `TerminalUi::handle_key` e `handle_mouse`, que **devolvem ações** em vez de enviá-las. Os eventos da rede passam por `handle_event`.
- Os testes chamam esses métodos e renderizam a interface num terminal virtual (`TestBackend`), verificando o texto da tela.
- `ui/editor.rs` (barra de entrada) e `ui/menu.rs` (menus como dados) têm testes próprios.

Ver [Testes](Testes#tui).

## Modo daemon

`--daemon` roda sem TUI, para bots e servidores:
- imprime os eventos no stdout (conexões identificadas, mensagens, voz, telas, arquivos);
- **aceita automaticamente** todas as ofertas de arquivo (⚠️ ver [riscos](Transferencia-de-Arquivos#limitações-e-riscos));
- não lê o stdin, então não há como digitar comandos;
- só inicializa o áudio com `--synth-audio` ou `--auto-voice`.

## Logs

- TUI sem `--log-file`: logs desligados, para não bagunçar a tela.
- `--daemon`: logs `INFO` no stdout.
- `--log-file arquivo.log`: logs `DEBUG` do libp2p e da aplicação. Os eventos mostrados na TUI (ex.: "Identidade confirmada") **não** vão para o log.

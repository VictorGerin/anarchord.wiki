# CLI e TUI

[← Home](Home) · Código: [`main.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/main.rs), [`ui.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/ui.rs)

## Argumentos

| Argumento | Padrão | Descrição |
|---|---|---|
| `-n`, `--nick <nick>` | `Peer` | Nick exibido (salvo na identidade) |
| `-p`, `--port <porta>` | `0` | Porta TCP+QUIC. `0` escolhe uma livre nos dois protocolos |
| `--identity-file <arquivo>` | `identity.json` | Arquivo da [identidade](Identidade) |
| `--connect <multiaddr>` | — | Conecta direto a um endereço ao iniciar |
| `--channel <canal>` | `geral` | Canal de texto inicial |
| `--auto-voice <sala>` | — | Entra numa sala de voz ao iniciar |
| `--daemon` | desligado | Sem TUI; eventos no stdout ([modo daemon](#modo-daemon)) |
| `--synth-audio` | desligado | Transmite uma melodia gerada na sala de voz |
| `--synth-video` | desligado | Transmite vídeo sintético 640×360 |
| `--no-auto-bootstrap` | desligado | Desliga a DHT e os trackers (só mDNS e `--connect`) |
| `--log-file <arquivo>` | — | Grava logs `DEBUG` (tracing) no arquivo |

## Comandos do chat

Interpretados por `parse_user_input` (`main.rs`). Qualquer texto que não seja comando vira mensagem no canal atual.

| Comando | Efeito |
|---|---|
| `<texto>` | Mensagem no canal atual |
| `/join <canal>` | Troca de canal de texto |
| `/peers` | Pares Anarchord conectados e total de conexões |
| `/voice join <sala>` · `/voice leave` | Entra / sai de uma sala de voz |
| `/mute` | Liga/desliga o microfone |
| `/devices` | Lista dispositivos de áudio |
| `/send <par> <arquivo>` | Oferece um arquivo a um par (nick, PeerId ou prefixo da pubkey) |
| `/accept <hash>` · `/reject <hash>` | Aceita / recusa uma oferta (prefixo do hash) |
| `/screen list` | Lista monitores |
| `/screen start [monitor] [qualidade]` | Transmite a tela (padrão: 0 e 720) |
| `/screen stop` | Para a transmissão |
| `/screen watch <par>` | Abre a tela de outro par numa janela |
| `/quit` | Encerra o nó (avisa os trackers) |

## TUI

```
┌ Anarchord Core v0.1.0 ─────────────────────────────────────────────────────────┐
│ ⚡ ANARCHORD P2P | Usuário: Alice | Chave: 587f3bae... | Canal: #geral | 🎙️ ... │
└────────────────────────────────────────────────────────────────────────────────┘
┌ Chat #geral ─────────────────────────────────┐┌ Membros #geral [Swarm: 1] ─────┐
│ ⚙️  Endereço de escuta: /ip4/...              ││ 👤 Alice (Você)                │
│ 🤝 Par conectado: Bob                        ││ 🟢 Bob (224d73)                │
│ [#geral] Bob: olá!                           │└────────────────────────────────┘
│                                              │┌ Sala de Voz [🔊 sala1] (2) ────┐
│                                              ││ Alice, Bob [FALANDO]           │
└──────────────────────────────────────────────┘└────────────────────────────────┘
┌ Digite uma mensagem ou comando (/send <par> <arquivo>, /mute, /quit) ──────────┐
│ ❯ _                                                                            │
└────────────────────────────────────────────────────────────────────────────────┘
 📢 STATUS: ...
```

| Área | Conteúdo |
|---|---|
| Cabeçalho | Nick, início da chave, canal atual, estado do microfone |
| Chat | Mensagens e eventos do sistema (`⚙️`) |
| Membros | Quem está no canal atual ([presença](Chat-e-Salas#presença-na-sala)); `[Swarm: N]` = pares Anarchord identificados |
| Sala de voz | Membros da sala e quem está falando |
| Barra de progresso | Aparece durante transferências de arquivo |
| Status | Último evento do sistema |

**Teclado e mouse**
- `Enter` envia; `Backspace` apaga; `Ctrl+C` ou `/quit` sai.
- **Clicar num membro** preenche `/send <nick> ""` para enviar um arquivo a ele.
- No Windows, o crossterm gera eventos de tecla pressionada e solta; a TUI ignora os de soltar para não duplicar caracteres.

### Como a TUI é testável

O loop da TUI recebe `UiEvent` (da rede) e envia `UiAction` (do usuário). O tratamento dos eventos fica em `TerminalUi::handle_event`, separado do terminal, e os testes renderizam a interface num terminal virtual (`ratatui::backend::TestBackend`) para verificar o texto na tela. Ver [Testes](Testes#tui).

## Modo daemon

`--daemon` roda sem TUI, para bots e servidores:
- imprime os eventos no stdout (conexões identificadas, mensagens, voz, telas, arquivos);
- **aceita automaticamente** todas as ofertas de arquivo (⚠️ ver [riscos](Transferencia-de-Arquivos#limitações-e-riscos));
- não lê o stdin: não há como digitar comandos. O código para isso existe no `main.rs`, mas está desligado (`if args.daemon && false`);
- só inicializa o áudio com `--synth-audio` ou `--auto-voice`.

## Logs

- TUI sem `--log-file`: logs desligados, para não bagunçar a tela.
- `--daemon`: logs `INFO` no stdout.
- `--log-file arquivo.log`: logs `DEBUG` do libp2p e da aplicação no arquivo. Os eventos da aplicação mostrados na TUI (como "Identidade confirmada") **não** vão para o log, porque usam `println!` ou mensagens para a TUI.

# Chat e salas

[← Home](Home) · Código: [`api.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/api.rs), [`community/`](https://github.com/VictorGerin/anarchord/tree/main/crates/p2p-core/src/community), [`presence.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/presence.rs)

## Canais de texto

Cada canal é um tópico Gossipsub dentro de um **espaço** (`community::channel_topic`):

| Espaço | Tópico | Canais |
|---|---|---|
| 🌐 Lobby | `p2p-anarchord/channel/<canal>` | qualquer nome: `/join jogos` cria e entra |
| 🏰 Servidor | `p2p-anarchord/server/<id>/channel/<canal>` | só os da configuração do servidor ([Servidores](Servidores-e-Moderacao)) |

Ao iniciar, o nó entra no Lobby, no canal de `--channel` (padrão `geral`). Clicar num canal no painel "Canais" da TUI também entra nele.

## Mensagem de chat

```rust
pub struct ChatMessage {
    pub channel_id: String,
    pub author_pubkey: String,   // User ID (Ed25519, hex)
    pub author_name: String,     // nick
    pub text: String,
    pub timestamp: u64,          // segundos Unix
    pub signature: Vec<u8>,      // Ed25519 sobre "canal:texto:timestamp"
}
```

`ChatMessage::new_signed` assina com a identidade do autor. No recebimento, **`ChatMessage::verify(publisher)`** exige duas coisas:
1. a assinatura confere com `author_pubkey`;
2. **quem publicou na rede é o próprio autor**: o PeerId de origem (o `source` do Gossipsub, garantido pelo modo `Strict`) precisa corresponder à `author_pubkey`.

A segunda checagem impede alguém de se passar por outra pessoa ou de republicar mensagens antigas dela. Mensagens que falham são descartadas.

Num servidor, também são descartadas mensagens de quem está **banido** e, se o servidor estiver fechado, de quem está **fora da allow-list**. Quem está banido nem consegue enviar: a TUI avisa.

Não há histórico: só recebe a mensagem quem está conectado e inscrito no canal no momento do envio.

## Convites

Para entrar num servidor é preciso o id dele (64 caracteres), que não dá para copiar na TUI, porque ela captura o mouse. Por isso:
- `/server invite` publica no 🌐 Lobby #geral uma mensagem de convite com o id;
- quem recebe vê `💡 Convite de Alice: digite /server accept para entrar`;
- `/server accept` entra no servidor do último convite recebido.

## Presença na sala

O painel "Membros #canal" mostra quem está **inscrito no tópico do canal atual**, mesmo que ainda não tenha mandado mensagem.

`presence::channel_members` cruza:
- quem está inscrito no tópico (`gossipsub.all_peers()`, mantido a partir das mensagens SUBSCRIBE entre pares conectados);
- quem é quem, pelo mapa `PeerId → (nick, pubkey)` preenchido pelo [Identify](Identidade#agent_version-como-os-pares-descobrem-o-nick-um-do-outro).

A lista é recalculada quando chega o Identify de alguém, quando alguém entra ou sai do tópico, quando um par desconecta e quando você troca de canal ou de espaço. Nós que não são Anarchord (como os da DHT) nunca aparecem. `[Swarm: N]` no título conta os pares Anarchord identificados.

## Testes

- `api::tests`: mensagem assinada aceita, texto adulterado e personificação recusados, conversão pubkey ↔ PeerId.
- `two_nodes::test_chat_author_is_bound_to_publisher`: entre dois nós reais, a mensagem genuína é aceita e a falsificação ("sou a Carol") é recusada.
- `two_nodes::test_chat_message_delivered_between_nodes`
- `presence::tests`: um par conectado aparece como membro sem mandar mensagem; um par de outro canal não aparece.
- `ui::tests`: a TUI mostra e remove membros, e limpa os membros ao trocar de espaço.

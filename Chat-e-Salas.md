# Chat e salas

[← Home](Home) · Código: [`api.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/api.rs), [`presence.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/presence.rs), `main.rs`

## Canais de texto

Cada canal é um tópico Gossipsub: `p2p-anarchord/channel/<canal>` (função `presence::channel_topic`). Ao iniciar, o nó entra no canal de `--channel` (padrão `geral`). Com `/join <canal>`, ele sai do tópico atual e entra no novo.

Não há lista central de canais: qualquer nome vira um canal, e quem digitar o mesmo nome se encontra nele.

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

O remetente assina `"{canal}:{texto}:{timestamp}"` com a sua chave e publica o JSON no tópico do canal. Mensagens com `author_pubkey` igual à do próprio nó são ignoradas no recebimento.

> ⚠️ **A assinatura não é verificada no recebimento.** Além disso, nada liga o `author_pubkey` ao PeerId de quem publicou. Na prática, qualquer nó pode publicar uma mensagem dizendo ser outra pessoa. Ver [limitações](Limitacoes-e-Roadmap).

Não há histórico: só recebe a mensagem quem está conectado e inscrito no canal no momento do envio.

## Presença na sala

A lista "Membros #canal" da TUI mostra quem está **inscrito no tópico do canal atual**, mesmo que ainda não tenha mandado mensagem.

`presence::channel_members(gossipsub, peer_metadata, tópico)` cruza duas informações:
- **quem está inscrito no tópico**: `gossipsub.all_peers()`, que o Gossipsub mantém a partir das mensagens SUBSCRIBE trocadas entre pares conectados;
- **quem é quem**: o mapa `PeerId → (nick, pubkey)` preenchido pelo [Identify](Identidade#agent_version-como-os-pares-descobrem-o-nick-um-do-outro).

A lista é recalculada e enviada à TUI (`UiEvent::ChannelMembers`) quando:
- chega o Identify de um par Anarchord;
- alguém entra ou sai do tópico do canal atual (`gossipsub::Event::Subscribed` / `Unsubscribed`);
- um par Anarchord desconecta;
- o usuário troca de canal.

Pares que não são Anarchord (como os nós do IPFS da DHT) nunca aparecem, porque não têm `agent_version` Anarchord.

O título do painel mostra `[Swarm: N]`, o número de pares Anarchord identificados em qualquer canal.

## Testes que cobrem esta funcionalidade

- `presence::tests::test_connected_peer_appears_as_room_member_without_chatting`: dois nós reais se veem como membros sem trocar mensagens.
- `presence::tests::test_peer_in_other_channel_is_not_a_member`
- `two_nodes::test_chat_message_delivered_between_nodes`: uma mensagem sai de Alice e chega a Bob.
- `ui::tests::*`: a TUI mostra e remove membros corretamente.

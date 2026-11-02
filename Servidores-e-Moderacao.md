# Servidores e moderação

[← Home](Home) · Código: [`server.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/server.rs)

> 🧩 Implementado e testado no core, mas **ainda não ligado à interface nem à rede**: nenhum comando do CLI cria servidores, e manifestos e ações de moderação não são publicados nem recebidos.

## Ideia

Um "servidor" (no sentido do Discord: uma comunidade com canais) não roda em lugar nenhum. Ele é um **manifesto assinado**: quem tem a chave do servidor define nome, canais, moderadores e banidos, e qualquer nó consegue verificar matematicamente que o manifesto é autêntico.

## Manifesto (`ServerMetadata`)

```rust
pub struct ServerPayload {
    pub server_id: String,           // pubkey Ed25519 da identidade do servidor (hex)
    pub name: String,
    pub version: u64,                // incrementa a cada atualização
    pub channels: Vec<Channel>,      // id, nome, tipo: Text | Voice | ScreenShare
    pub moderators: Vec<String>,     // pubkeys
    pub banned_users: Vec<String>,   // pubkeys
}

pub struct ServerMetadata {
    pub payload: ServerPayload,
    pub signature: Vec<u8>,          // Ed25519 do server_id sobre o JSON do payload
}
```

- `ServerMetadata::new_signed(identidade, nome, canais)`: cria a versão 1. O `server_id` é a pubkey da identidade que assina.
- `verify_signature()`: confere a assinatura com a chave em `server_id`. Um atacante não consegue forjar um manifesto em nome de outro servidor.
- `sign_update(identidade)`: incrementa `version` e reassina. Só funciona com a identidade dona do servidor.
- `add_moderator`, `remove_moderator`, `ban_user`, `unban_user`: alteram o payload e reassinam.
- `save_to` / `load_from`: persistem em JSON. `load_from` verifica a assinatura ao carregar.
- `is_moderator(pubkey)`: o dono do servidor é sempre moderador.

## Ações de moderação (`ModerationAction`)

Moderadores (que não têm a chave do servidor) agem por **ações assinadas**:

```rust
pub struct ModerationActionPayload {
    pub server_id: String,
    pub action: ModerationType,      // Ban | Unban | Kick
    pub target_pubkey: String,
    pub moderator_pubkey: String,
    pub timestamp: u64,
    pub reason: String,
}
```

`ModerationAction::verify(&servidor)` aceita a ação só se:
1. ela é para este servidor (`server_id` igual);
2. quem assinou é moderador segundo o manifesto atual;
3. a assinatura Ed25519 confere.

## Pontos de atenção para quando for integrado

- A assinatura é feita sobre `serde_json::to_vec(&payload)`. Funciona entre nós Rust com a mesma struct, mas JSON não tem forma canônica: outra implementação (ou uma mudança na ordem dos campos) pode gerar bytes diferentes e invalidar assinaturas. Um formato canônico evita isso.
- Ações de moderação não têm proteção contra replay além do `timestamp`.
- Falta definir como manifestos e ações se propagam (ex.: tópico Gossipsub por servidor, com a versão mais alta vencendo) e como os nós aplicam bans (ignorar mensagens de pubkeys banidas).

## Testes

`server::tests`: criação e verificação de manifesto, rejeição de manifesto forjado e fluxo de moderação (moderador legítimo aceito, impostor rejeitado).

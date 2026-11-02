# Identidade

[← Home](Home) · Código: [`crates/p2p-core/src/identity.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/identity.rs)

No Anarchord não há conta, e-mail ou senha. A identidade de um usuário é um **par de chaves Ed25519** gerado localmente. A chave pública (em hexadecimal, 64 caracteres) é o **User ID**.

## Arquivo de identidade

`UserIdentity::load_or_create(path)` carrega o arquivo ou cria uma identidade nova. O padrão é `identity.json` no diretório atual (`--identity-file` muda o caminho).

```json
{
  "version": 1,
  "created_at": 1793622471,
  "user_id": "587f3bae7457995f2009c6fb46f3e26180652939da01ee1f26b06a3e08471276",
  "profile": {
    "display_name": "Alice",
    "bio": null,
    "avatar_base64": null,
    "banner_color": "#5865F2"
  },
  "keys": {
    "algorithm": "Ed25519",
    "private_key_pem": "-----BEGIN PRIVATE KEY-----\n...",
    "public_key_pem": "-----BEGIN PUBLIC KEY-----\n..."
  }
}
```

- As chaves ficam em **PKCS#8 / SPKI PEM**, formatos padrão legíveis por outras ferramentas.
- Ao carregar, o `user_id` é recalculado a partir da chave privada e comparado ao do arquivo. Se não bater, o carregamento falha.
- **A chave privada fica em texto puro.** Qualquer um que leia o arquivo pode se passar pelo usuário. O `.gitignore` ignora `identity*.json` e `*.key`.

### Formatos antigos

`load_or_create` aceita, além do JSON:
- arquivo binário de 32 bytes (a chave privada crua, formato legado);
- arquivo PEM puro.

Nos dois casos a identidade é migrada automaticamente para o JSON.

## Nick

O nick (`profile.display_name`) é salvo no arquivo. Ao iniciar o CLI:
- se `--nick` foi passado (diferente do padrão `Peer`), ele substitui o salvo;
- se o arquivo ainda tem o nick padrão `Anonymous Peer`, ele é trocado pelo `--nick`.

As mensagens usam sempre o nick da identidade, não o argumento bruto.

## Da identidade ao PeerId do libp2p

A mesma chave Ed25519 vira a identidade de rede: `to_libp2p_keypair()` converte para o `Keypair` do libp2p e o **PeerId** (`12D3KooW...`) é derivado dela. Ou seja, User ID e PeerId são duas representações da mesma chave.

## agent_version: como os pares descobrem o nick um do outro

O protocolo Identify do libp2p troca um texto livre chamado `agent_version`. O Anarchord usa:

```
anarchord:<nick>:<pubkey hex>
```

- `make_agent_version(nick, pubkey)` monta o texto (em `node.rs`).
- `parse_agent_version(texto)` extrai `(nick, pubkey)`. A pubkey é o **último** campo, então nicks contendo `:` funcionam. Agentes que não começam com `anarchord:` (ex.: nós do IPFS) são ignorados.

Quando o Identify de um par Anarchord chega, o CLI registra `PeerId → (nick, pubkey)` e o par passa a aparecer na interface. Ver [Chat e salas](Chat-e-Salas#presença-na-sala).

## Assinaturas

`UserIdentity::sign(bytes)` assina qualquer conteúdo com Ed25519. É usado por:
- mensagens de chat, verificadas no recebimento ([Chat e salas](Chat-e-Salas));
- ações de moderação de moderadores ([Servidores e moderação](Servidores-e-Moderacao)).

Servidores têm uma **chave própria**, separada da identidade pessoal: ela assina os blocos da cadeia de configuração e os certificados de moderador. A identidade pessoal de quem cria o servidor fica registrada na gênese com nível 0.

`api::pubkey_hex_from_peer_id` faz o caminho inverso do PeerId: extrai a pubkey Ed25519 embutida nele. É assim que o nó sabe quem publicou uma mensagem.

Além disso, toda mensagem Gossipsub é assinada pelo libp2p com a chave do nó (`MessageAuthenticity::Signed`).

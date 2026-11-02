# Transferência de arquivos

[← Home](Home) · Código: [`file_transfer.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/file_transfer.rs), `main.rs`

## Protocolo

Três mensagens, todas no tópico global `p2p-anarchord/direct-files`:

```rust
pub enum FileTransferMessage {
    Offer(FileOffer),        // remetente → destinatário
    Decision(FileDecision),  // destinatário → remetente (aceita / recusa)
    Chunk(FileChunk),        // remetente → destinatário (blocos de 64 KB)
}
```

```mermaid
sequenceDiagram
    participant A as Alice (remetente)
    participant B as Bob (destinatário)
    A->>A: lê o arquivo inteiro, calcula SHA-256
    A->>B: Offer {hash, nome, tamanho, total_chunks, recipient_pubkey}
    Note over B: TUI: "/accept <hash>"<br/>daemon: aceita sozinho
    B->>A: Decision {hash, accepted: true}
    loop cada bloco de 64 KB (pausa de 20 ms)
        A->>B: Chunk {hash, index, total, data}
    end
    B->>B: monta na ordem, verifica SHA-256, salva em downloads/
```

### Detalhes

- **Identificador da transferência**: o SHA-256 do arquivo inteiro (`calculate_file_hash`). Os comandos `/accept` e `/reject` aceitam um prefixo do hash (a TUI mostra os 8 primeiros caracteres).
- **Destinatário**: `/send <par> <arquivo>` procura o par por nick, PeerId ou prefixo da pubkey entre os pares identificados. A oferta leva a `recipient_pubkey`, e só o destinatário reage a ela.
- **Blocos**: `chunk_file` fatia em blocos de `CHUNK_SIZE` = 64 KB. Em JSON cada bloco fica com ~250 KB, abaixo do limite de 1 MB do Gossipsub.
- **Montagem**: `FileReceiver` guarda os blocos num `HashMap` (aceita fora de ordem), informa o progresso em % e, completo, monta na ordem e compara o SHA-256. Se não bater, o arquivo é descartado.
- **Destino**: `$HOME/downloads/<nome>`. Sem `HOME` (comum no Windows), `./downloads/<nome>`.
- **Aspas no caminho**: `/send Bob "C:\fotos\ferias 2026.png"` funciona; aspas são removidas.

## Limitações e riscos

> ⚠️ Estes problemas existem no código atual.

| Problema | Consequência |
|---|---|
| **Nome do arquivo vem do remetente sem sanitização** (`download_dir.join(&file_name)`) | Um nome como `../../algo` ou um caminho absoluto pode gravar fora da pasta de downloads. **Combinado com o aceite automático do modo daemon, qualquer par pode gravar arquivos na máquina do daemon.** |
| Tópico global | Todos os nós recebem todos os blocos de todas as transferências da rede (privacidade e banda). |
| Envio dentro do loop principal | Os `sleep(20 ms)` entre blocos rodam no loop de eventos: **o nó inteiro para** (chat, voz, tela) durante o envio. Um arquivo de 10 MB (160 blocos) trava o nó por ~3 s. |
| Sem limite de tamanho | A oferta pode anunciar qualquer tamanho; o arquivo inteiro fica em memória nos dois lados. |
| Sem retransmissão | O Gossipsub não garante entrega. Um bloco perdido deixa a transferência incompleta para sempre. |
| JSON | `Vec<u8>` em JSON ocupa ~4x mais banda. |

Correções sugeridas em [Limitações e roadmap](Limitacoes-e-Roadmap): sanitizar o nome (só o último componente, sem `..`), usar um protocolo de stream direto (request-response do libp2p) em vez de Gossipsub, enviar blocos numa tarefa separada e limitar o tamanho.

## Testes

`file_transfer::tests`: fatiar e remontar com blocos fora de ordem, detectar arquivo corrompido e serializar as mensagens.

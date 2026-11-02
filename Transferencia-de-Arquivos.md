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
- **Nome seguro** (`sanitize_file_name`): fica só o último componente (separando por `/` e `\`), caracteres de controle e `<>:"/\|?*` saem, pontos e espaços no fim são removidos, nomes reservados do Windows (`CON`, `NUL`, `COM1`...) ganham `_` na frente e o nome é limitado a 120 caracteres mantendo a extensão. Se sobrar nada, vira `arquivo.bin`.
- **Gravação** (`save_received_file`): cria o arquivo sem sobrescrever (`nome (1).ext`, `nome (2).ext`...) e confere que ele ficou dentro da pasta de downloads.
- **Tamanho máximo**: ofertas acima de `MAX_FILE_SIZE` = **512 MiB** são recusadas com aviso na TUI.
- **Aspas no caminho**: `/send Bob "C:\fotos\ferias 2026.png"` funciona; aspas são removidas.

## Limitações e riscos

> ⚠️ Estes problemas existem no código atual.

| Problema | Consequência |
|---|---|
| Tópico global de arquivos | Todos os nós recebem todos os blocos de todas as transferências da rede (privacidade e banda). |
| Envio dentro do loop principal | Os `sleep(20 ms)` entre blocos rodam no loop de eventos: **o nó inteiro para** (chat, voz, tela) durante o envio. Um arquivo de 10 MB (160 blocos) trava o nó por ~3 s. |
| Arquivo inteiro em memória | Até 512 MiB ficam em memória nos dois lados durante a transferência. |
| Sem retransmissão | O Gossipsub não garante entrega. Um bloco perdido deixa a transferência incompleta para sempre. |
| JSON | `Vec<u8>` em JSON ocupa ~4x mais banda. |

Correções sugeridas em [Limitações e roadmap](Limitacoes-e-Roadmap): usar um protocolo de stream direto (request-response do libp2p) em vez de Gossipsub e enviar blocos numa tarefa separada.

## Testes

`file_transfer::tests`: fatiar e remontar com blocos fora de ordem, detectar arquivo corrompido e serializar as mensagens.

# Transferência de arquivos (enxame)

[← Home](Home) · Código: [`files/`](https://github.com/VictorGerin/anarchord/tree/main/crates/p2p-core/src/files), [`runtime/files.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/runtime/files.rs)

Um arquivo compartilhado numa sala **não é enviado a ninguém**. A sala recebe só uma oferta pequena. Quem quiser pede o arquivo e baixa os pedaços **direto de quem já tem**, de vários pares ao mesmo tempo. Quem baixou passa a distribuir também. É o efeito torrent, como no BitTorrent e no IPFS (Bitswap).

```mermaid
sequenceDiagram
    participant A as Alice (publica)
    participant S as Sala (Gossipsub)
    participant B as Bob
    participant C as Carol
    A->>S: Offer {CID do manifesto, nome, tamanho}
    S-->>B: oferta
    S-->>C: oferta
    B->>A: GetManifest (direto, /anarchord/files/1)
    A-->>B: manifesto assinado (CID de cada pedaço)
    B->>S: Want (quem tem?)
    A->>S: Have {mapa de pedaços}
    B->>A: GetPiece 0, 3, 7…
    C->>B: GetPiece 1 (Bob já tem)
    C->>A: GetPiece 2…
    B->>S: Have (a cada 5 s, com os pedaços novos)
```

## Peças

| Peça | O que é |
|---|---|
| **Pedaço** | Bloco de **256 KB**, identificado por um **CID** no formato do IPFS (CIDv1, codec `raw`, SHA-256). O mesmo CID que o `ipfs add --raw-leaves` gera |
| **Manifesto** | Nome, tamanho, tamanho do pedaço, CID de cada pedaço e quem publicou, **assinado**. O CID do manifesto é o identificador do arquivo: o manifesto confere com o CID, e cada pedaço confere com o manifesto |
| **Oferta** | `Offer` na sala: CID do manifesto, nome, tamanho, quem publicou e, em servidor, a chave do arquivo |
| **Mapa de pedaços** | `Have`: um bit por pedaço que o par tem |
| **Pedido** | `Want`: "estou baixando este arquivo"; quem tem pedaços responde com `Have` |

## Protocolo direto `/anarchord/files/1`

Request-response do libp2p, numa conexão existente (direta ou por relay), cifrada pelo transporte:

| Pedido | Resposta |
|---|---|
| `GetManifest(cid)` | Manifesto |
| `GetBitfield(cid)` | Mapa de pedaços |
| `GetPiece(cid, índice)` | Bytes do pedaço, **crus**: só 5 bytes de cabeçalho |
| `Offer(...)` | Oferta direta a um par (`/send`), sem passar por sala nenhuma |

Respostas especiais: `NotFound` (não tenho ou você não pode pedir) e `Busy`. Quadros com tamanho prefixado; pedidos acima de 4 KB e respostas acima de 2 MB são recusados.

## O motor (`FileEngine`)

O motor não faz IO de rede. Ele recebe o que chegou (mensagens da sala, pedidos, respostas, provedores da DHT, ticks) e devolve ações (`Request`, `Publish`, `Provide`, `FindProviders`, `Event`). Por isso dá para testá-lo com vários motores ligados em memória.

- **Pedaços mais raros primeiro.** O empate é sorteado, para que downloads simultâneos peçam pedaços diferentes e troquem entre si.
- **Limites:** até **4 pedidos por par** e **16 no total** em andamento.
- **Conferência:** cada pedaço é conferido pelo CID ao chegar. Um par que manda pedaço errado leva uma "falta", e com 3 faltas é ignorado naquele arquivo.
- **Timeouts:** 15 s por pedaço e 10 s pelo manifesto. O pedido volta para a fila e vai para outro par.
- **Busca por pares:** sem ninguém para pedir, pergunta de novo na sala (`Want`, a cada 15 s) e, para arquivos públicos, na DHT (a cada 30 s).
- **Fica inscrito na sala do arquivo** enquanto o download estiver em andamento, mesmo que o usuário troque de canal ou o app reinicie. É lá que chegam os mapas de pedaços.

## Disco

- **Sem cópia em memória:** quem publica serve direto do arquivo original, e o arquivo nunca fica inteiro na memória.
- **Durante o download:**
  - `<downloads>/.parcial/<pubkey8>/<cid>.part` já tem o tamanho final, e cada pedaço é gravado na posição dele.
  - `<cid>.json` guarda o manifesto, a chave e a sala de origem.
  - `<cid>.have` guarda o mapa de pedaços.
- **Retomada:** ao abrir, o app retoma os downloads pela metade.
- **No fim:** confere tudo e move o arquivo para `<downloads>/` com **nome sanitizado** e **sem sobrescrever** (`nome (1).ext`). Depois continua compartilhando.
- **Tamanho máximo:** **4 GB** (limitado pelo tamanho do manifesto, ~1 MB nesse caso).

## Servidores e privacidade

- **Oferta:** vai pelo tópico do servidor, **cifrada com MLS**, e leva uma **chave aleatória do arquivo** (ChaCha20-Poly1305).
- **Pedaços:** são cifrados com essa chave antes de calcular os CIDs.
  - Qualquer par pode servir e conferir os pedaços sem conseguir lê-los.
  - O nonce é o índice do pedaço, então a cifragem é determinística: todo semeador gera os mesmos bytes.
- **Quem pode pedir:** um semeador de servidor só atende quem é membro do grupo MLS. Para os outros, até o manifesto é `NotFound`.
- **Banido:** sai do grupo MLS e não vê as novas ofertas.
- **No Lobby:** tudo é público, e os arquivos são anunciados na DHT Amino com a chave no formato do IPFS (o multihash do CID). Arquivos de servidor ficam fora da DHT.

## Comandos

| Comando | Efeito |
|---|---|
| `/share <arquivo>` | Compartilha na sala atual (o manifesto é montado numa thread separada) |
| `/send <par> <arquivo>` | Oferece só a um par; só ele pode baixar |
| `/get <id>` · `/accept <id>` | Baixa (o `id` são 8 caracteres do CID, mostrados na oferta) |
| `/reject <id>` | Recusa a oferta (some da lista) |
| `/files` | Ofertas, downloads (com % e número de pares) e arquivos compartilhados |
| `/unshare <id ou nome>` | Para de compartilhar ou cancela um download (apaga o parcial) |

O arquivo fica disponível enquanto o app estiver aberto. O [`anarchord-agent`](CLI-e-TUI#anarchord-agent-nó-sem-interface) com `--auto-accept` baixa toda oferta (bots e testes).

## Testes

- **Motor:** com vários nós em memória.
  - **Troca entre quem baixa:** dois nós baixam juntos enquanto o publicador só manda uma cópia, e eles trocam o resto entre si.
  - **Quem baixou passa a distribuir:** com o publicador fora do ar, o próximo baixa de quem já tinha baixado.
  - **Proteções:** par adulterado ignorado, arquivo de servidor só para membros, oferta direta só para o destinatário, retomada.
- **Rede real:** CID igual ao do IPFS, protocolo, arquivo de 3 pedaços entre dois nós libp2p.
- **CLI:** `/share` e `/get` digitados na TUI, até o arquivo em disco.
- **[Laboratório](Laboratorio-de-Testes):**
  - enxame com queda do publicador;
  - download de 24 MB interrompido e retomado;
  - arquivo pelo relay atrás de NAT simétrico;
  - rede com perda e latência.

## Limitações

- **Ofertas só para quem está online:** a oferta chega a quem está na sala na hora, como uma mensagem de chat. Quem entra depois não a vê.
- **Compartilhamento acaba ao fechar o app:** os arquivos param de ser compartilhados e não voltam sozinhos ao reabrir. Só os downloads pela metade são retomados.

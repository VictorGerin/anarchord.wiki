# Rede e protocolos

[← Home](Home) · Código: [`node.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/node.rs), [`protocol/behaviour.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/protocol/behaviour.rs)

Toda a rede é construída sobre o [libp2p](https://libp2p.io/) 0.54, em `P2PNode::with_options(identity, NodeOptions { port, relay_server, lab, mdns })` (o `P2PNode::new(identity, porta)` usa os padrões).

## Transportes

| Camada | Escolha |
|---|---|
| Transporte | **TCP** e **QUIC** (`quic-v1`, sobre UDP), ativos ao mesmo tempo |
| Criptografia | Noise no TCP; TLS 1.3 embutido no QUIC |
| Multiplexação | Yamux no TCP; nativa no QUIC |
| DNS | Resolve `/dns4`, `/dns6` e `/dnsaddr` (necessário para os bootstrap do IPFS) |
| Relay | Cliente Circuit Relay v2 (endereços `/p2p-circuit`); servidor opcional (`relay_server`) para nós públicos que se oferecem como relay |

As features `rsa` e `dns` do libp2p estão ligadas porque os nós de bootstrap da DHT Amino usam chaves RSA e endereços `/dnsaddr/`.

### Porta compartilhada TCP/QUIC

O nó escuta na **mesma porta** em TCP e UDP:

```
/ip4/0.0.0.0/tcp/<porta>
/ip4/0.0.0.0/udp/<porta>/quic-v1
```

Com `--port 0` (padrão), `pick_shared_tcp_udp_port()` procura uma porta livre ao mesmo tempo em TCP e UDP. Isso importa porque o anúncio nos trackers BitTorrent carrega **uma** porta só, e quem descobre o nó tenta TCP e QUIC nela. A porta efetiva fica em `P2PNode::listen_port`.

Conexões sem uso são fechadas após **60 s** (`idle_connection_timeout`).

## Behaviours

O `AppBehaviour` combina 10 protocolos:

| Behaviour | Para quê |
|---|---|
| `kademlia` | DHT Amino do IPFS (`/ipfs/kad/1.0.0`): descoberta de outros nós Anarchord ([detalhes](Descoberta-e-NAT#dht-amino-do-ipfs)) |
| `gossipsub` | Todas as mensagens de aplicação (chat, voz, tela, arquivos) |
| `identify` | Troca de endereços, protocolos suportados e `agent_version` ([Identidade](Identidade#agent_version-como-os-pares-descobrem-o-nick-um-do-outro)) |
| `mdns` | Descoberta automática na rede local (opcional: desligado no laboratório, para os testes de descoberta não serem contaminados) |
| `ping` | Mantém e mede as conexões |
| `autonat` | Descobre se o nó é alcançável de fora (público) ou está atrás de NAT |
| `dcutr` | Hole punching: promove uma conexão via relay a conexão direta |
| `relay_client` | Reserva endereços em relays públicos quando atrás de NAT |
| `relay_server` | Atende como relay (só com `relay_server`). Circuitos de até 1 GB e 1 hora: o padrão do libp2p (128 KB, 2 min) só serve para sinalização, e nossos relays carregam chat, voz e arquivos de quem não consegue hole punching |
| `files` | Protocolo `/anarchord/files/1` (request-response): manifestos e pedaços de arquivo direto entre dois pares ([Arquivos](Transferencia-de-Arquivos)) |

O protocolo do Identify se apresenta como `/p2p-anarchord/1.0.0`.

## Gossipsub

Configuração em `node.rs`:

| Parâmetro | Valor | Motivo |
|---|---|---|
| `heartbeat_interval` | 500 ms | Malha converge rápido |
| `max_transmit_size` | 1 MB | Comporta keyframes de vídeo (os arquivos não passam pelo Gossipsub) |
| `mesh_n` / `mesh_n_low` / `mesh_n_high` | 2 / 1 / 12 | Funciona até com 2 nós (testes locais) |
| `mesh_outbound_min` | 0 | Permite malha só com conexões de entrada |
| `flood_publish` | `true` | Publica para todos os inscritos no tópico imediatamente |
| `validation_mode` | `Strict` | Toda mensagem precisa de autor e assinatura válidos. É o que permite ligar o autor de uma mensagem de chat a quem a publicou |
| autenticidade | `Signed` | Mensagens publicadas por este nó são assinadas com a chave dele |

### Tópicos

| Tópico | Conteúdo | Quem se inscreve |
|---|---|---|
| `p2p-anarchord/channel/<canal>` | `ChatMessage` | Quem está no canal de texto (padrão `geral`) |
| `p2p-anarchord/voice/<sala>` | `VoicePacket` | Quem está na sala de voz |
| `p2p-anarchord/server/<id>` | `ServerMessage` (blocos, ações, pedidos de cadeia) | Membros do servidor |
| `p2p-anarchord/server/<id>/channel/<canal>` | `ChatMessage` | Quem está no canal do servidor |
| `p2p-anarchord/server/<id>/voice/<sala>` | `VoicePacket` | Quem está na sala de voz do servidor |
| `p2p-anarchord/screens` | `ScreenAnnounce` (a cada 2 s) | Todos no Lobby |
| `p2p-anarchord/peers/v1` | `PeerList` (troca de pares) | Todos |
| `p2p-anarchord/screens/<stream>` | `ScreenPacket` | Quem assiste aquela stream |
| `p2p-anarchord/server/<id>/screens` e `.../screens/<stream>` | Anúncio e quadros, cifrados com MLS | Membros / quem assiste |
| `p2p-anarchord/dm/<hash16>` | `DirectMessage` (`KeyOffer` e `Message` E2EE) | Os dois participantes da conversa 1:1 |
| `p2p-anarchord/mailbox/v1` | `MailboxMessage` (`StoreRequest`, `StoreAccepted`, `StoreRejected`, `Deliver`, `ReceiptAck`) | Todos os nós (guardiões armazenam envelopes de amigos) |
| `p2p-anarchord/mail/<hash16>` | `MailboxMessage::Deliver` | Destinatário do envelope offline |

**Arquivos:**
- **Na sala:** só passam mensagens pequenas do enxame (`SwarmMessage`): a oferta, o mapa de pedaços de cada par e o pedido "quem tem?". Elas vão no tópico do canal, cifradas com MLS em servidor.
- **Fora dos tópicos:** manifesto e pedaços vão direto entre dois pares, pelo protocolo `/anarchord/files/1`.
- **Sem tópico global:** um nó só recebe os bytes de um arquivo que ele pediu.

**Tela:** o tópico de telas só leva anúncios, e os quadros vão num tópico por stream, inscrito só por quem assiste.

## Formato das mensagens

Toda mensagem publicada num tópico vai num envelope binário ([`wire.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/wire.rs)):

```
[versão: 1 byte][tipo: 1 byte][corpo: postcard]
```

| Tipo | Mensagem |
|---|---|
| 1 | `ChatMessage` ([Chat](Chat-e-Salas)) |
| 2 | `VoicePacket` ([Voz](Voz)) |
| 3 | `SwarmMessage` (oferta, mapa de pedaços, pedido) ([Arquivos](Transferencia-de-Arquivos)) |
| 4 | `ScreenPacket` (quadro de vídeo) ([Tela](Compartilhamento-de-Tela)) |
| 5 | `ScreenAnnounce` |
| 6 | `ServerMessage` (só no tópico de controle de servidor) ([Servidores](Servidores-e-Moderacao)) |
| 7 | `PeerList` (troca de pares) ([Descoberta](Descoberta-e-NAT#troca-de-pares)) |
| 8 | `DirectMessage` (`KeyOffer` efêmero X25519 + `Message` E2EE ChaCha20-Poly1305) |
| 9 | `MailboxMessage` (store-and-forward offline via guardiões amigos `Sign-then-Seal`) |

- **O tipo vem no byte:** o receptor não precisa adivinhar. Versão diferente, tipo desconhecido ou corpo ilegível: a mensagem é descartada.
- **[postcard](https://postcard.jamesmunns.com/)** é compacto e determinístico, e tem a especificação do formato publicada. Bytes (áudio, vídeo, assinaturas, dados MLS) viajam como bytes: um quadro de 20 KB ocupa ~20 KB, contra mais de 3x em JSON.
- **No disco continua JSON** (identidade, servidores, estado MLS, downloads parciais), legível. O helper `b64` escreve bytes como base64 no JSON e como bytes crus no binário.

### Assinaturas canônicas

Tudo o que é assinado (chat, blocos da cadeia, certificados, ações de moderação, manifestos de arquivo) é assinado sobre `wire::signing_bytes(domínio, corpo)`:

```
"anarchord/<domínio>/v1" + 0x00 + postcard(corpo)
```

- **Canônico:** a mesma estrutura sempre gera os mesmos bytes, então outra implementação que siga a especificação do postcard verifica as mesmas assinaturas.
- **Separação de domínio:** uma assinatura de chat não serve como assinatura de bloco.
- **Corrige uma ambiguidade antiga:** o chat assinava o texto `"canal:texto:data"`, e dois pares canal/texto diferentes podiam produzir o mesmo texto assinado.

A mudança de formato quebrou a compatibilidade com versões anteriores: nós antigos não se entendem com os novos, e as cadeias de servidor salvas antes ficaram com assinaturas inválidas.

## Ciclo de vida de uma conexão

```mermaid
sequenceDiagram
    participant A as Nó A
    participant B as Nó B
    A->>B: dial (TCP ou QUIC)
    A-->B: handshake Noise/TLS (autentica os PeerIds)
    A-->B: Identify (endereços, protocolos, agent_version)
    Note over A,B: Se B fala /ipfs/kad, A adiciona B à tabela da DHT<br/>Se B oferece relay HOP, vira candidato a relay
    A-->B: Gossipsub: troca de inscrições (SUBSCRIBE) e GRAFT
    Note over A,B: A partir daqui as mensagens dos tópicos em comum fluem
```

Quando várias conexões com o mesmo par existem (ex.: TCP e QUIC, ou duas interfaces de rede), o libp2p mantém todas. O core só considera o par desconectado quando `num_established` chega a 0, e avisa a interface com `NetworkEvent::Connected` na primeira conexão (indicando se é relayada) e de novo quando surge a primeira conexão direta (ex.: depois do hole punching).

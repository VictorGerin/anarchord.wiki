# Rede e protocolos

[← Home](Home) · Código: [`node.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/node.rs), [`protocol/behaviour.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/protocol/behaviour.rs)

Toda a rede é construída sobre o [libp2p](https://libp2p.io/) 0.54, em `P2PNode::new(identity, porta)`.

## Transportes

| Camada | Escolha |
|---|---|
| Transporte | **TCP** e **QUIC** (`quic-v1`, sobre UDP), ativos ao mesmo tempo |
| Criptografia | Noise no TCP; TLS 1.3 embutido no QUIC |
| Multiplexação | Yamux no TCP; nativa no QUIC |
| DNS | Resolve `/dns4`, `/dns6` e `/dnsaddr` (necessário para os bootstrap do IPFS) |
| Relay | Cliente Circuit Relay v2 (endereços `/p2p-circuit`) |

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

O `AppBehaviour` combina 8 protocolos:

| Behaviour | Para quê |
|---|---|
| `kademlia` | DHT Amino do IPFS (`/ipfs/kad/1.0.0`): descoberta de outros nós Anarchord ([detalhes](Descoberta-e-NAT#dht-amino-do-ipfs)) |
| `gossipsub` | Todas as mensagens de aplicação (chat, voz, tela, arquivos) |
| `identify` | Troca de endereços, protocolos suportados e `agent_version` ([Identidade](Identidade#agent_version-como-os-pares-descobrem-o-nick-um-do-outro)) |
| `mdns` | Descoberta automática na rede local |
| `ping` | Mantém e mede as conexões |
| `autonat` | Descobre se o nó é alcançável de fora (público) ou está atrás de NAT |
| `dcutr` | Hole punching: promove uma conexão via relay a conexão direta |
| `relay_client` | Reserva endereços em relays públicos quando atrás de NAT |

O protocolo do Identify se apresenta como `/p2p-anarchord/1.0.0`.

## Gossipsub

Configuração em `node.rs`:

| Parâmetro | Valor | Motivo |
|---|---|---|
| `heartbeat_interval` | 500 ms | Malha converge rápido |
| `max_transmit_size` | 1 MB | Comporta keyframes de vídeo e blocos de arquivo em JSON |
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
| `p2p-anarchord/screens/<stream>` | `ScreenPacket` | Quem assiste aquela stream |
| `p2p-anarchord/server/<id>/screens` e `.../screens/<stream>` | Anúncio e quadros, cifrados com MLS | Membros / quem assiste |
| `p2p-anarchord/direct-files` | `FileTransferMessage` | Todos |

O tópico `direct-files` é global: todo nó recebe todos os blocos de arquivo da rede, mesmo os que não são para ele. A tela não tem mais esse problema: o tópico de telas só leva anúncios, e os quadros vão num tópico por stream assinado só por quem assiste. Ver [limitações](Limitacoes-e-Roadmap).

## Mensagens de aplicação

Todas são serializadas em **JSON** (`serde_json`). O loop principal identifica o tipo tentando desserializar em ordem:

1. `ChatMessage` ([Chat](Chat-e-Salas))
2. `VoicePacket` ([Voz](Voz))
3. `FileTransferMessage` ([Arquivos](Transferencia-de-Arquivos))
4. `ScreenPacket` ([Tela](Compartilhamento-de-Tela))
5. `ScreenAnnounce` (depois do `ScreenPacket`, porque um quadro também desserializaria como anúncio)

No servidor, assinaturas (`signature` de blocos, certificados e ações) e os dados MLS (`key_package`, `commit`, `welcome`) são gravados como **string base64** (`crate::b64`, que ainda aceita o formato antigo em array). Os demais campos `Vec<u8>` (áudio, vídeo, blocos de arquivo) viram arrays de números em JSON, o que **aumenta o tamanho em ~3,5x**. Um keyframe de 96 KB em 1080p trafega como ~340 KB. Trocar por um formato binário está no [roadmap](Limitacoes-e-Roadmap).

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

Quando várias conexões com o mesmo par existem (ex.: TCP e QUIC, ou duas interfaces de rede), o libp2p mantém todas. O CLI só considera o par desconectado quando `num_established` chega a 0.

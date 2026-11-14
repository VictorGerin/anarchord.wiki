# Testes

[← Home](Home)

## Como rodar

```bash
# Suíte principal: unitários, integração com nós reais e os dois cores conversando
cargo test --workspace --lib --bins --test two_nodes --test runtime

# Suíte de integração do runtime (recomendado limitar concorrência em debug; timeout configurável via ANARCHORD_TEST_TIMEOUT_SECS, padrão 40s)
cargo test -p p2p-core --test runtime -- --test-threads=2

# CI (GitHub Actions): .github/workflows/ci.yml (check, test, clippy em ubuntu-latest) e .github/workflows/lab.yml (Anarchlab Docker + artefatos em lab/results/)

# Laboratório distribuído: nós em contêineres atrás de NATs reais (Docker)
python lab/run.py

# Benchmark de FPS do encoder (rodar em release; em debug tende a falhar por desempenho)
cargo test --release -p p2p-core --test benchmark_video_fps
```

## Suítes

| Suíte | Onde | Testes | O que cobre |
|---|---|---|---|
| Unitários do core | `crates/p2p-core/src/**` | 113 | Identidade, formato binário e assinaturas, chat, tracker, DHT, relay, voz, tela, **enxame de arquivos** (CID, manifesto, armazenamento, protocolo, motor com vários nós em memória), servidores, MLS, presença |
| Integração do core | `crates/p2p-core/tests/two_nodes.rs` | 7 | Dois `P2PNode` reais em localhost: Identify, chat ligado ao autor, porta TCP/QUIC, cadeia de servidor e **arquivo pelo protocolo do enxame** |
| Runtime do core | `crates/p2p-core/tests/runtime.rs` | 2 | Dois `Core` completos conversando só por `CoreCommand`/`CoreEvent`: ciclo de vida de um servidor (convite, chave do grupo, moderação, ban, histórico) e compartilhamento de arquivo |
| CLI e TUI | `crates/p2p-cli/src/**` | 50 | Parser de comandos, texto dos eventos, barra de entrada, menus, cliques, e **`/share` e `/get` digitados na TUI** passando pela ponte e por dois cores reais |
| Benchmark | `crates/p2p-core/tests/benchmark_video_fps.rs` | 1 | Encoder H.264 ≥ 30 FPS em 640×360 |
| Laboratório | `lab/` | 15 cenários | Nós em contêineres atrás de roteadores NAT reais, numa rede isolada, com sniffer de pacotes brutos ([página própria](Laboratorio-de-Testes)) |

### Do mais rápido ao mais completo

1. **Unitários**: lógica pura, em milissegundos. O motor do enxame, por exemplo, é testado com vários nós ligados em memória (troca de pedaços entre quem baixa, par que manda pedaço adulterado, retomada).
2. **`two_nodes`**: dois nós libp2p reais em localhost, dirigidos diretamente.
3. **`runtime`**: dois nós completos, controlados como uma interface faria: só comandos e eventos.
4. **CLI**: o mesmo, mas a partir do texto digitado na TUI (`/share`, `/get`, `/files`, `/unshare`, `/reject`).
5. **Laboratório**: vários nós, cada um atrás do seu NAT, com relay, tracker e DHT do próprio laboratório, rede ruim, quedas e reinícios.

### Integração com dois nós reais (`two_nodes.rs`)

Sobem dois `P2PNode` de verdade em `127.0.0.1` e conversam pela rede:

| Teste | Verifica |
|---|---|
| `test_identify_exchanges_nick_and_pubkey` | O Identify troca `agent_version` e cada lado lê o nick e a pubkey corretos do outro |
| `test_chat_message_delivered_between_nodes` | Uma `ChatMessage` publicada por Alice chega a Bob |
| `test_tcp_and_quic_listen_on_same_port` | TCP e QUIC escutam na mesma porta |
| `test_quic_connection_on_shared_port` | Dá para conectar por QUIC nessa porta |

Cada teste usa um tópico com nome aleatório, para não se misturar com nós Anarchord reais na rede local (o mDNS fica ligado).

### Presença na sala

Também com dois nós reais (`runtime/chat.rs`): verificam que um par conectado e inscrito no canal aparece como membro **sem ter mandado mensagem**, e que um par em outro canal não aparece. São os testes de regressão de um bug real em que Alice e Bob conectavam mas não apareciam um para o outro.

### TUI

`ui/mod.rs` renderiza a interface num terminal virtual de 140×40 (`TestBackend`) e procura texto na tela. Teclado e mouse são simulados com `handle_key` e `handle_mouse`, que devolvem as ações em vez de enviá-las.

Exibição:
- o próprio nick sempre aparece em "Membros";
- um par presente na sala aparece com o início da pubkey (`Bob (224d73)`);
- quem sai da sala some da lista;
- membros de outro canal só aparecem depois de trocar para esse canal;
- desconexão atualiza o contador `[Swarm: N]`;
- mensagens de chat e membros da sala de voz são exibidos.

Interação:
- **F1 → Criar servidor → digitar o nome → Enter** gera `/server create <nome>`; resposta obrigatória vazia mantém o diálogo aberto; Esc cancela;
- navegação com ↑↓, números e Esc; submenu "Trocar de espaço" lista os servidores;
- itens de servidor só aparecem dentro de um servidor;
- clique num membro → menu → Banir ▸ 7 dias → motivo gera `/server ban Bob 7d spam`;
- clique num canal entra nele; botão direito abre o menu do canal; clique em item do menu;
- comandos não aparecem como mensagem no chat; `/help` abre a ajuda;
- ↑ recupera o histórico; Tab completa nicks; PgUp rola o chat; Ctrl+C sai mesmo com menu aberto.

`ui/editor.rs` e `ui/menu.rs` têm testes próprios: edição com cursor, histórico (inclusive persistido em disco), Tab, menus por contexto.

Esses testes já encontraram bugs reais: o título do painel de membros era cortado e o contador do swarm nunca aparecia; o clique no membro usava a lista errada; e, no fluxo completo de servidor, **um moderador conseguia banir a identidade pessoal do dono** (corrigido registrando o dono na gênese da cadeia).

### Servidores

Ver a lista em [Servidores e moderação](Servidores-e-Moderacao#testes). Destaques:
- **ação incluída na cadeia depois da revogação não tem efeito, mesmo com data falsa anterior**;
- revogação desfaz as ações provisórias do moderador nos membros;
- fork resolvido da mesma forma em todos os membros, qualquer que seja a ordem de chegada;
- fluxo completo entre dois cores reais (`tests/runtime.rs`): convite, entrada, **chave do grupo recebida, mensagem cifrada entregue**, certificado, recusa por nível, revogação, ban de 1 h, **banido removido do grupo e sem acesso às mensagens seguintes**, e histórico com tudo registrado;
- o mesmo fluxo entre dois NATs no [laboratório](Laboratorio-de-Testes).

### Compartilhamento de tela

| Teste | Verifica |
|---|---|
| `encoder::test_encoder_keyframe_then_smaller_p_frames` | Primeiro frame é keyframe; o seguinte é P-frame e menor |
| `encoder::test_encoder_forces_keyframe_on_resolution_change` | Mudar a resolução força keyframe |
| `encoder::test_downscale_keeps_aspect_and_even_dimensions` | Dimensões pares, proporção mantida, sem ampliar |
| `encoder::test_quality_and_bitrate_mapping` | Tabela de qualidade e limites de bitrate |
| `decoder::test_h264_roundtrip_preserves_dimensions_and_content` | Codifica e decodifica mantendo dimensões e brilho médio |
| `decoder::test_keyframe_gate_*` | O gate espera o primeiro keyframe e ressincroniza após descarte |
| `screen::test_synthetic_stream_delivers_decodable_frames` | O pipeline completo gera quadros decodificáveis |
| `screen::test_external_source_frames_are_downscaled_and_streamed` | Caminho de Android/iOS: frames entregues de fora são reduzidos e transmitidos |
| `screen::test_restart_does_not_revive_previous_session` | Parar e reiniciar não ressuscita threads antigas |

## Laboratório com Docker

Ver [Laboratório de testes distribuídos](Laboratorio-de-Testes): `python lab/run.py` sobe, para cada cenário, nós em contêineres atrás de roteadores NAT reais (cone ou simétrico), numa rede sem internet com relay, raiz da DHT e tracker próprios. Um orquestrador em Python controla cada nó pelo stdin/stdout e valida os eventos.

## Ferramentas de medição (examples)

| Example | Comando | O que mede |
|---|---|---|
| `screen_profile` | `cargo run --release -p p2p-core --example screen_profile -- 1280 [motion]` | Cada etapa do pipeline de tela (captura, redução, YUV, encode, serialização, decode) |
| `encoder_profile` | `cargo run --release -p p2p-core --example encoder_profile -- 1280 [noise]` | Configurações do encoder lado a lado, com rolagem simulada ou ruído |
| `screen_capture_check` | `cargo run --release -p p2p-core --example screen_capture_check -- 720` | Pipeline real por 5 s: FPS, keyframes, tamanho médio |
| `moving_window` | `cargo run --release -p p2p-cli --example moving_window -- 12 [noise]` | Abre uma janela animada em tela cheia, para medir a captura com movimento |

Uso combinado: rodar o `moving_window` em segundo plano e, com ele na tela, o `screen_capture_check`. Ver [Benchmarks](Benchmarks).

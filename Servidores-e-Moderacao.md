# Servidores e moderação

[← Home](Home) · Código: [`community/`](https://github.com/VictorGerin/anarchord/tree/main/crates/p2p-core/src/community) (core), [`spaces.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-cli/src/spaces.rs) (comandos)

## Espaços: o Lobby e os servidores

Toda conversa acontece num **espaço**:

| Espaço | Dono | Canais | Moderação |
|---|---|---|---|
| **🌐 Lobby** | ninguém | qualquer nome (`/join jogos`) | nenhuma |
| **🏰 Servidor** | quem tem a chave do servidor | definidos na configuração | moderadores com certificado, bans, allow-list |

O Lobby existe porque numa rede sem servidor central **não há como achar um servidor sem já conhecê-lo**. É no Lobby que as pessoas se encontram e trocam convites. Os canais de cada servidor ficam num namespace próprio de tópicos (`p2p-anarchord/server/<id>/channel/<nome>`), então o `#geral` de um servidor não se mistura com o `#geral` do Lobby nem com o de outro servidor.

## O que é um servidor

Não existe máquina nenhuma. **Um servidor é uma cadeia de blocos de configuração assinada por uma chave própria**, a chave do servidor:

- O **id do servidor** é a pubkey dessa chave (64 caracteres hex).
- Quem tem a chave privada (`<identidade>.servers/<id>.owner-key.json`) é o **dono**. Só ele escreve blocos.
- Todos os membros guardam a cadeia e calculam o mesmo estado a partir dela: nome, canais, moderadores, bans, allow-list e política de certificados.

### A cadeia de configuração ("blockchain" sem mineração)

```
Bloco n (assinado pela chave do servidor)
  altura n · hash do bloco n-1 · data UTC do dono
  entradas: [ criar canal, emitir/revogar certificado, ban (até), desban,
              allow-list +/−, fechar/abrir, política, incluir ação de moderador ]
```

Como **só a chave do servidor escreve**, não há disputa nem consenso: é uma cadeia de hashes assinada, como o histórico do Git. Cada membro verifica assinatura e encadeamento. Adulterar um bloco quebra a corrente, e um arquivo salvo adulterado perde a cadeia a partir do ponto alterado.

O **bloco 0 (gênese)** traz o nome, os canais iniciais (`#geral` e `🔊 voz`), a **identidade pessoal do dono** e a política de certificados. `/server history` mostra a cadeia inteira, ou seja, o **histórico versionado** de todas as alterações, com data UTC.

```mermaid
flowchart LR
    G["#0 gênese<br/>'Rust Guild', dono"] --> B1["#1 certificado<br/>Bob, nível 1"] --> B2["#2 inclui ação<br/>Bob baniu X (3d)"] --> B3["#3 revoga<br/>certificado do Bob"] --> B4["#4 dono baniu Y<br/>(permanente)"]
```

## Níveis

| Nível | Quem |
|---|---|
| **0** | o dono: a chave do servidor **e** a identidade pessoal registrada na gênese |
| **1, 2, …** | moderadores, conforme o certificado (número maior = menos autoridade) |
| — | membros comuns |

Regras:
- **Só se age sobre quem tem nível maior.** Um moderador nível 1 bane membros e moderadores nível 2, mas não outro nível 1 nem o dono.
- **Só se desfaz ban de quem tem nível igual ou maior.** Um nível 2 não desfaz ban de nível 1, e ninguém desfaz ban do dono.

## Certificados de moderador

O dono emite um certificado assinado pela chave do servidor:

```
serial · servidor · pubkey do moderador · nível · permissões [Ban, Admit] · emitido em · válido até
```

- **A atribuição é instantânea.** O moderador anexa o certificado a cada ação, e qualquer membro valida a ação sem precisar da configuração mais recente. O certificado também é publicado na cadeia, então todos sabem quem modera (`/server info`).
- **A validade é limitada**: 7 dias por padrão, configurável (`/server policy 7d 2d`).
- **A renovação é automática.** Quando um certificado entra na **janela de renovação** (padrão: os últimos 2 dias), o dono renova sozinho assim que fica online. Ninguém precisa estar online ao mesmo tempo: o novo certificado vai para a cadeia e o moderador pega quando voltar. Se o dono ficar fora a janela inteira, o certificado expira, e na dúvida o sistema fica com menos poder.
- **A revogação é feita na cadeia** (`/server mod remove`). Ela só vale para quem já recebeu o bloco. A validade curta limita o pior caso.

## Ações de moderação

| Quem age | Como |
|---|---|
| **Dono** | Grava direto num bloco: o efeito é definitivo na hora |
| **Moderador** | Assina uma **ação** com o próprio certificado e a publica. Ela vale **na hora, como provisória**, para quem recebe |

Quando o dono fica online, a **manutenção automática** inclui as ações provisórias válidas num bloco (**consolidação**), e elas viram definitivas.

### Moderador bloqueado: as ações dele são desfeitas

A ordem que vale é a **posição na cadeia**, não a data declarada. Uma ação de moderador só tem efeito definitivo se entrar na cadeia **enquanto o certificado dele é válido**. Então:

- Um moderador revogado que continua mandando ações, mesmo **com datas falsas anteriores à revogação**, não consegue nada: as ações dele entram na cadeia depois do bloco de revogação e não têm efeito.
- Ações provisórias dele que estavam valendo nos membros são **desfeitas** assim que o bloco de revogação chega (`↩️ N ação(ões) de moderação desfeita(s)`).
- Ações dele já consolidadas **antes** da revogação continuam. O dono pode desfazê-las uma a uma.

Outras proteções:
- Ações datadas mais de 5 minutos no futuro são recusadas.
- Um certificado roubado sem a chave do moderador não serve, porque a ação precisa da assinatura dele.
- A mesma ação nunca é aplicada duas vezes.

### Bans com duração

`/server ban Bob 3d spam` bane por 3 dias (`30m`, `12h`, `3d`, `2w` ou `perm`). O ban guarda a data de fim (UTC) e **expira sozinho**: cada membro compara com o próprio relógio.

## Criptografia de ponta a ponta (MLS)

Chat, voz e tela de um servidor trafegam **cifrados** com [MLS (RFC 9420)](https://www.rfc-editor.org/rfc/rfc9420), via o crate `openmls` ([`community/e2ee.rs`](https://github.com/VictorGerin/anarchord/blob/main/crates/p2p-core/src/community/e2ee.rs)). Quem não está no grupo vê só bytes ilegíveis, mesmo assinando os tópicos.

- **Cada servidor é um grupo MLS** (group id = id do servidor). Suíte `MLS_128_DHKEMX25519_AES128GCM_SHA256_Ed25519`.
- **A chave MLS de cada pessoa é a própria chave Ed25519 da identidade**, e a credencial é a pubkey. Quem está no grupo é exatamente quem diz ser. Ao receber, o remetente autenticado pelo MLS precisa bater com o autor declarado em chat, voz e tela, ou o pacote é descartado.
- **Só o nó do dono administra o grupo** (Commits): as épocas ficam lineares e não há fork. Commits de qualquer outro membro são ignorados.
- **Welcome só do dono.** O id do servidor é público, então qualquer um poderia criar um grupo MLS com o mesmo id e mandar um Welcome para atrair um membro. O que o membro mandasse a partir daí seria lido pelo atacante. Por isso o `join` só aceita o Welcome se quem o enviou for o dono registrado na cadeia. A checagem confere a **credencial e também a chave de assinatura**, porque numa credencial básica a pubkey não fica presa à chave que assina.
- **Commit "fora de sincronia" só do dono.** Um Commit de época futura não pode ser verificado. Ele só faz o membro descartar o grupo (e pedir entrada de novo) se quem o publicou no Gossipsub for o dono. Sem isso, qualquer um derrubaria o grupo de todos repetidamente.

```mermaid
sequenceDiagram
    participant B as Bob (entrando)
    participant A as Dono
    participant M as Membros
    B->>A: KeyPackage (pacote de chave, a cada 15 s até entrar)
    A->>A: autorizado? (não banido; allow-list se fechado)
    A->>M: Commit (adiciona Bob: nova época)
    A->>B: Welcome (chave do grupo, só para o Bob)
    Note over B,M: conversa cifrada entre todos
    A->>M: Commit (remove banido: troca a chave)
    Note over B,M: o removido não decifra mais nada
```

| Situação | O que acontece |
|---|---|
| Entrar | O membro publica o pacote de chave. O dono, quando online, admite se ele tiver direito e manda o Welcome |
| **Ban ou saída da allow-list** | A manutenção do dono remove a pessoa do grupo: **a chave é trocada** e ela não lê, não ouve e não vê mais nada do servidor |
| Membro perdeu um Commit (estava offline) | Descarta o grupo local e pede entrada de novo; o dono troca a folha antiga pela nova |
| Pacotes repetidos logo depois da admissão | Ignorados por 60 s (o Welcome pode estar a caminho), para não gerar trocas de chave em cascata |
| Desbanido | Pode pedir entrada de novo e é readmitido |

O estado MLS fica em `<identidade>.servers/mls-state.json`.

**Limitações**
- **Entrar e ser removido do grupo depende do dono online.** Conversar não: os membros que já estão no grupo cifram e decifram entre si.
- Até o dono aplicar a remoção, o filtro por ban continua valendo como proteção extra (o banido é ignorado, mas ainda decifra).
- Um membro desonesto pode repassar o conteúdo decifrado. Nenhuma criptografia impede isso.

**O que a DHT pode e não pode fazer**
- **O que fica na DHT:** só "quem está online neste servidor" (registro de provedor). Configuração, nome e dono não ficam lá.
- **Anunciar-se sem a chave do servidor não dá poder nenhum:** blocos, certificados e ações exigem assinaturas que a pessoa não tem, e o conteúdo é cifrado.
- **Ataque Sybil:** muitos PeerIds falsos anunciados na chave do servidor podem impedir quem entra de achar os membros. Não falsifica nada, mas é negação de serviço (ver [Limitações](Limitacoes-e-Roadmap)).

## Servidor fechado (allow-list)

`/server close` fecha o servidor. A partir daí só participam o dono, os moderadores ativos e quem está na **allow-list** (`/server allow <par>`; moderadores com a permissão `Admit` também podem admitir):
- membros **ignoram mensagens** de quem está fora;
- membros **não entregam a cadeia** a quem está fora (o pedido de cadeia é identificado pelo PeerId de quem publicou).

Com a [criptografia MLS](#criptografia-de-ponta-a-ponta-mls), quem está fora da allow-list **não é admitido no grupo** e não consegue ler o conteúdo, mesmo sabendo o id e se inscrevendo nos tópicos.

## Fork

Se a chave do dono for usada em dois lugares ao mesmo tempo, podem surgir dois blocos diferentes na mesma altura. A regra é determinística: **vence o de menor hash**. Todos os membros escolhem o mesmo ramo, qualquer que seja a ordem em que os blocos chegaram, e a interface avisa (`⚠️ Fork na cadeia...`).

## Rede

Mensagens no tópico de controle `p2p-anarchord/server/<id>`:

| Mensagem | Uso |
|---|---|
| `ChainRequest { from_height }` | Quem entrou (ou está atrasado) pede os blocos a partir de uma altura |
| `Blocks { blocks }` | Blocos novos ou em resposta (até 32 por mensagem) |
| `Action(ModAction)` | Ação de moderador ainda não consolidada |

- Quem entra no tópico recebe a cadeia de quem já está nele (a cada 2 s no máximo por servidor).
- Enquanto a cadeia não chega, o pedido é repetido a cada 5 s.
- Se chega um bloco com lacuna, o membro pede os que faltam.
- Os membros anunciam o servidor na **DHT** (chave `anarchord-server:<id>`), para quem entra achar membros online mesmo sem conexão prévia.

## Persistência

Em `<identidade>.servers/`, ao lado do arquivo de identidade (cada identidade tem a sua):
- `<id>.server.json`: blocos da cadeia e ações provisórias;
- `<id>.owner-key.json`: chave do servidor, **só no nó do dono**. `/server leave` **nunca** apaga esse arquivo.

## Comandos

| Comando | Quem |
|---|---|
| `/server create <nome>` · `/server invite` | qualquer um · membro |
| `/server accept` · `/server join <id>` · `/server switch <nome\|lobby>` · `/lobby` | qualquer um |
| `/server list` · `/server info` · `/server history` · `/server leave` | membro |
| `/server channel add <nome> [voz]` · `/server channel remove <nome>` | dono |
| `/server mod add <par> [nível]` · `/server mod remove <par>` | dono |
| `/server close` · `/server open` · `/server policy <validade> <janela>` | dono |
| `/server ban <par> [duração] [motivo]` · `/server unban <par>` | dono, moderador (`Ban`) |
| `/server allow <par>` · `/server disallow <par>` | dono, moderador (`Admit`) |

Tudo isso também está nos menus da TUI (F1 e clique num membro). Ver [CLI e TUI](CLI-e-TUI).

## Testes

- `community::e2ee::tests` (9): troca de mensagens cifradas, quem está fora não decifra, **removido perde o acesso**, Commit de quem não é o dono é ignorado, pacote de chave precisa ser de quem publicou, membro fora de sincronia volta, desbanido é readmitido, regras de entrada do dono, persistência.
- `community::chain::tests` (13): encadeamento, blocos forjados, lacunas, fork convergente, **ação incluída depois da revogação sem efeito (inclusive com data falsa)**, regras de nível, ban de autoridade superior, ban temporário, certificado expirado, permissão, data no futuro, allow-list, janela de renovação, identidade pessoal do dono como nível 0.
- `community::tests` (14): sincronização, lacuna, ação provisória → consolidada, **revogação desfazendo ações provisórias**, renovação automática, política configurável, servidor fechado, persistência e arquivo adulterado.
- `community::cert::tests` (4): certificados forjados ou alterados, certificado roubado e durações.
- `two_nodes::test_server_chain_sync_and_moderation_over_network`: sincronização, certificado, ação provisória e consolidação entre dois nós reais.
- `p2p-cli` `test_server_invite_join_and_ban_flow`: convite, entrada, certificado, recusa por nível, revogação, ban de 1 h e histórico igual nos dois nós, usando as mesmas funções da interface.

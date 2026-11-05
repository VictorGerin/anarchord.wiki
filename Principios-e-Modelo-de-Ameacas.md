# Princípios e modelo de ameaças

[← Home](Home)

Decisões de projeto que orientam as propostas. Uma proposta que contraria um princípio precisa dizer por quê.

## Princípios

### Servidor como convenção
Um servidor é uma **convenção**: os membros aceitam a estrutura e as regras gravadas na [cadeia de configuração](Servidores-e-Moderacao), e cada membro aplica as regras ao validar o que recebe. Não há autoridade central.

- **Poderes exclusivos valem.** Os membros aceitam que só o dono (ou um moderador certificado com a permissão) faz certas ações: Commits do MLS, admissão, edição e consolidação da cadeia. Quem mais tentar é simplesmente ignorado.
- **Infraestrutura não pode ser exclusiva.** O funcionamento básico (ser encontrado na DHT, conectar, conversar, repassar, guardar histórico) não pode depender de alguém com cargo estar online. Esses papéis ficam abertos a qualquer membro.
- **Perda da chave do dono é responsabilidade do dono.** Os membros podem recriar o servidor com um novo dono, como acontece em qualquer plataforma quando o dono perde o acesso.

### O Lobby é público
O Lobby não tem privacidade por design: chat, voz e tela vão em claro (assinados). Conversa privada é em servidor ou DM.

### A identidade é do usuário
Backup e guarda do `identity.json` são responsabilidade do usuário. O projeto protege a chave em disco ([#45](https://github.com/VictorGerin/anarchord/issues/45)), mas não oferece recuperação.

### Segurança na mensagem, não no transporte
O gossipsub é um pub/sub público: qualquer um que saiba o tópico se inscreve e publica. Toda proteção está na mensagem: **cifra** (MLS, chave de sessão das DMs), **assinatura** (identidade Ed25519) e **validação** no recebimento.

### Custo proporcional à presença
O custo de uma sala deve crescer com quem está **presente nela**, não com o número de registrados no servidor ([#53](https://github.com/VictorGerin/anarchord/issues/53), [#55](https://github.com/VictorGerin/anarchord/issues/55), [#56](https://github.com/VictorGerin/anarchord/issues/56)).

### Decisões locais
Defesas como o firewall ([#48](https://github.com/VictorGerin/anarchord/issues/48)) são decididas por cada nó, sem consenso nem autoridade.

## Modelo de ameaças

### Protegido
| O quê | Contra quem | Como |
|---|---|---|
| Conteúdo de servidor (chat, voz, tela) | quem não é membro, inclusive quem repassa | MLS |
| Conteúdo de canal efêmero/privado | membros do servidor fora do canal ([#46](https://github.com/VictorGerin/anarchord/issues/46)) | MLS por canal |
| Conteúdo de DM | todos menos os dois ([#36](https://github.com/VictorGerin/anarchord/issues/36), [#37](https://github.com/VictorGerin/anarchord/issues/37)) | chave de sessão efêmera (`X25519` + `ChaCha20-Poly1305`) e envelope `Sign-then-Seal` nos guardiões offline; vazar a identidade depois não revela sessões antigas, e guardiões não leem o texto nem falsificam a autoria |
| Abuso e spam em DMs (amigos unilaterais ou desconhecidos) | remetentes abusivos ou desconhecidos ([#48](https://github.com/VictorGerin/anarchord/issues/48)) | Firewall Assimétrico de DMs (`Friends` vs `Strangers`) com limites independentes, bloqueio progressivo (`1m → 5m → 30m → 24h`) e aviso único de cortesia E2EE |
| Autoria de mensagens e da configuração | falsificação | assinaturas Ed25519 |
| Grupo falso com o id público do servidor | atrair membros | Welcome/Commit só do dono registrado na cadeia |

### Aceito (não protegido)
| O quê | Por quê |
|---|---|
| IP visível para os pares conectados | inerente a P2P; o mesmo ocorre em outros apps |
| Conteúdo do Lobby | público por design |
| Metadados: quem participa de que tópico, horário e tamanho das mensagens, tipo de ação de controle ([#58](https://github.com/VictorGerin/anarchord/issues/58)) | conteúdo cifrado; revisão em [#47](https://github.com/VictorGerin/anarchord/issues/47) |
| Perda da identidade ou da chave do dono | responsabilidade do usuário/dono |
| DDoS volumétrico contra o IP de um nó | só o provedor resolve; o firewall local trata abuso de aplicação ([#48](https://github.com/VictorGerin/anarchord/issues/48)) |

### Em aberto
- Chaves em texto puro no disco e falta de atualização periódica das chaves ([#45](https://github.com/VictorGerin/anarchord/issues/45)).
- Nomes de tópicos legíveis e provedores na DHT ([#47](https://github.com/VictorGerin/anarchord/issues/47)).
- Autenticidade dos binários distribuídos ([#49](https://github.com/VictorGerin/anarchord/issues/49)).

## Roadmap
Os marcos estão nos [milestones do GitHub](https://github.com/VictorGerin/anarchord/milestones): **v0.2 Fundação** (versão do protocolo, releases assinados, endurecimento, firewall, métricas) → **v0.3 Servidores e convites** → **v0.4 Canais, DMs e histórico** → **v0.5 Escala e dispositivos**. A [#51](https://github.com/VictorGerin/anarchord/issues/51) (versão do protocolo) vem antes de qualquer mudança de formato.

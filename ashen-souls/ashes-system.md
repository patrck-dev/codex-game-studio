# Ashen Souls — Ashes & Hero Souls 1.2

**12/12/2026 — Regras de economia aprovadas pelo desenvolvedor; números iniciais configuráveis para playtest.** Ashes são o recurso coletável atual; não existem cristais como moeda do jogo. [Crystal Drop & Collection 1.1](crystal-system.html) é histórico, exclusivamente referência técnica de coleta. Esta atualização não comprova implementação.

| Recurso | Origem | Gasto |
|---|---|---|
| Gold / Moedas | Saldo de preparação reposto ao encerrar a run | Soul Contracts |
| Ashes / Cinzas | Inimigos derrotados, baús de chefes e recompensas específicas | Mastery Tree global |
| Hero Souls / Almas de Herói | Chefes e eventos | Melhorias individuais de almas despertas |

**Assets visuais:** [especificação, inventário e dependências técnicas](resources-rewards-visual-assets.md).

## 1. Recompensa de inimigos comuns
- Cada inimigo comum derrotado gera exatamente 1 objeto coletável de Ashes, de valor 1, independentemente de Enemy Level, profundidade, momento do spawn ou poder do jogador. A decisão substitui a proposta anterior de recompensa crescente por nível e toda a tabela antiga de cores/valores/probabilidades. Não criar raridades de Ashes.
- A quantidade é configurável para futuros testes, mas o baseline vigente é 1 para todos os comuns. Manter o valor de recompensa separado do Threat Cost; este continua inicialmente igual ao nível do inimigo.
- Hordas avançadas misturam inimigos mais fracos e fortes; a quantidade e frequência de inimigos devem ser calibradas em conjunto com a Soul Bar. Não alterar atributos ou recompensa em função do poder do jogador.
- Preservar coleta automática em direção à torre, salto/queda e atraso inicial de 1 s como baseline técnico compatível; contabilizar uma única vez na absorção. Não gerar números flutuantes por cada coleta. Feedback de absorção e preenchimento suave da barra, sem exibir seu valor numérico.

## 2. Contabilidade
Cada Ashes recebida incrementa uma vez o total da run e o progresso temporário da Soul Bar pelo mesmo valor. Escolher cartas não gasta saldo permanente. Ao finalizar uma run normal, inclusive derrota, creditar o total uma única vez e reconciliar drops pendentes apenas para recompensa permanente, sem cartas nem novas hordas após término. Excedente da Soul Bar preservado enquanto a run estiver ativa; escolhas acumuladas resolvidas sequencialmente. Ver [Soul Bar 1.1](roguelike-cards.md).

## 3. Baús de chefes regulares
| Caveiras | Ashes | Hero Souls | Soul Contract | Relíquia |
|---:|---:|---:|---|---|
| 1 | 10 | 5 | Common | Não |
| 2 | 10 | 10 | Rare | Possível |
| 3 | 10 | 15 | Epic | Não |

Valores iniciais para teste, configuráveis. Cada baú concede 10 Ashes no baseline, sem escala por caveiras. Hero Souls são universais, não vinculadas a uma classe. Os quatro baús intermediários somam 40 Ashes, 35 Hero Souls e quatro contratos (2 Common, 1 Rare, 1 Epic), sem contar eventos ou inimigos. Demon Lord concede 20 Ashes e 25 Hero Souls apenas em vitória elegível, sem Soul Contract ou relíquia, conforme P14.1. Recompensas de chefes secretos permanecem em aberto. Na confirmação do baú intermediário, contabilizar Ashes também na Soul Bar, reencarnar automaticamente o herói e processar escolhas pendentes antes da transição. Relíquias exclusivamente de chefes de duas caveiras. Ver [Boss System](boss-system.md).

## 4. Eventos
Ver [World Events 1.0](world-events.md). Cursed Altar: 3 Hero Souls + 5 Ashes; Forgotten Treasure: 50% 10 Ashes, 30% 5 Hero Souls, 20% 1 contrato (tier da profundidade); Treasure Goblin: 2 Hero Souls + 15 Ashes totais, sem drop extra; Abyssal Portal: 5 Hero Souls + 5 Ashes adicionais. Recompensas de sucesso automáticas e únicas; comuns gerados mantêm 1 Ashes por morte. Ashes alimentam total da run e Soul Bar. Não conceder relíquias em eventos. Falha não retira recompensas legítimas de inimigos já eliminados.

## 5. Integridade e validação
Morte lógica, coleta, baú, contrato e crédito final devem ser idempotentes; não duplicar recompensas em eventos simultâneos, cliques ou reload. Se existirem saves legados, preservar valor por migração versionada e idempotente. Regras de abandono/crash a especificar. Hero Lab é ambiente experimental isolado: nenhum saldo, descoberta, despertar, relíquia, recorde ou progresso permanente é concedido; testar mesmos resolvers do combate real. Medir Ashes por minuto, escolhas por profundidade, densidade de inimigos e recompensas por duração da run. Não fixar a densidade sem testes; não haver hordas regulares durante chefes.


## P14.1 — Recompensa terminal do Demon Lord (14/12/2026)

Baseline aprovada: 20 Ashes e 25 Hero Souls, contabilizadas no terminal transacional uma única vez apenas na vitória com torre viva; derrota simultânea prevalece. Sem contrato, relíquia ou cartas adicionais. Reconciliar drops pendentes para saldo permanente conforme regra vigente, sem alimentar escolhas pós-terminal. Recompensas intermediárias preservadas. P14.2 autorizada no playtest isolado, sem migração real.


## P14.2 — Validação do crédito terminal do Demon Lord (14/12/2026)

Conforme relato do Codex, vitória com torre viva concede 20 Ashes e 25 Hero Souls uma única vez, sem contrato, relíquia ou nova escolha. Derrota simultânea prevaleceu nas duas ordens testadas. Falha de gravação, nova tentativa e recarga preservaram crédito único em perfil isolado. Evidência relatada, não inspeção independente nem validação de saves reais. P14.2 aguarda aceite explícito; migração real bloqueada.

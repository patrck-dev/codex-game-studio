# Ashen Souls — Ashes & Hero Ashes 1.0

**12/12/2026 — Direção aprovada; migração pendente.** Substitui a nomenclatura e os usos de progressão de [Crystal Drop & Collection 1.1](crystal-system.html). Este documento não comprova implementação. A especificação anterior continua sendo referência técnica de drop/coleta até mudança explícita.

| Recurso | Origem | Gasto |
|---|---|---|
| Gold / Moedas | Saldo de preparação reposto ao encerrar a run | Soul Contracts |
| Ashes / Cinzas | Inimigos derrotados; coleta automática pela torre | Mastery Tree global |
| Hero Ashes / Cinzas Heroicas | Eventos e chefes | Melhorias individuais de almas despertas |

Ashes substituem os cristais/PM atuais. Preservar inicialmente exatamente um drop por inimigo derrotado, sorteio mutuamente exclusivo por nível, valores 1/2/3/5 e probabilidades legadas como baseline, salto/queda, coleta após 1 s em direção a CrystalCollectPoint e crédito único na absorção. Aparência final das Cinzas a definir. Não alterar tabela numérica por iniciativa própria; a futura progressão de dificuldade pode exigir reindexação dos níveis de drop.
Cada absorção incrementa uma vez o total ponderado da run e seu progresso na Soul Bar pelo mesmo valor; não debitar Ashes para cartas. O saldo permanente é creditado uma única vez no fechamento da run, inclusive derrota, com reconciliação dos drops pendentes. Esta reconciliação não abre cartas nem novas hordas.
Hero Ashes são recurso universal, não por classe. Quantidades, probabilidades, forma de entrega e persistência em casos de abandono/crash a especificar. Não usar moedas, Ashes comuns ou Hero Ashes de forma intercambiável.
Migrar saldo de PM para Ashes preservando valor; manter IDs ou migração versionada e idempotente. Testes de morte simultânea, coleta duplicada, save/load, reconciliação, derrota, transição e Hero Lab sem alteração de progresso.

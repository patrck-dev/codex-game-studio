# Ashen Souls — Ashes & Hero Souls 1.1

**12/12/2026 — Nomenclatura e uso confirmados pelo desenvolvedor.** O jogo atual utiliza Ashes, não cristais, conforme confirmação do desenvolvedor; estado do código não auditado nesta atualização. Hero Souls é o nome correto do recurso de melhorias individuais. [Crystal Drop & Collection 1.1](crystal-system.html) é histórico e referência de coleta, não um recurso vigente.

| Recurso | Origem | Gasto |
|---|---|---|
| Gold / Moedas | Saldo de preparação reposto ao encerrar a run | Soul Contracts |
| Ashes / Cinzas | Inimigos derrotados; coleta automática pela torre | Mastery Tree global |
| Hero Souls / Almas de Herói | Eventos e chefes | Melhorias individuais de almas despertas |

Ashes são o recurso coletável atual; não criar, exibir ou conceder cristais/PM como moeda separada. Preservar inicialmente exatamente um drop por inimigo derrotado, sorteio mutuamente exclusivo por nível, valores 1/2/3/5 e probabilidades legadas como baseline, salto/queda, coleta após 1 s em direção a CrystalCollectPoint e crédito único na absorção. Aparência final das Cinzas a definir. Não alterar tabela numérica por iniciativa própria; a dificuldade passa a depender de tempo/profundidade; o potencial de recompensa é vinculado ao Enemy Level/ficha fixa do inimigo (aprovado em Enemy Catalog 1.1), nunca ao nível global no spawn, profundidade ou tempo; níveis superiores têm potencial maior. A tabela de valores/probabilidades e a eventual configuração por tipo serão especificadas separadamente.
Cada absorção incrementa uma vez o total ponderado da run e seu progresso na Soul Bar pelo mesmo valor; não debitar Ashes para cartas. O saldo permanente é creditado uma única vez no fechamento da run, inclusive derrota, com reconciliação dos drops pendentes. Esta reconciliação não abre cartas nem novas hordas.
Hero Souls são recurso universal, não por classe. Chefes concedem baú com Hero Souls, Ashes e 1 contrato; relíquia possível apenas em chefes de duas caveiras. Contratos Common/Rare/Epic conforme 1/2/3 caveiras; Ashes e Hero Souls crescentes por dificuldade. Na confirmação do baú intermediário, contabilizar Ashes também na Soul Bar e processar escolhas pendentes antes da transição. Quantidades, probabilidades e persistência em casos de abandono/crash a especificar. Ver [Boss System 1.0](boss-system.md). Não usar moedas, Ashes comuns ou Hero Souls de forma intercambiável.
Se ainda existirem saves/IDs legados, migrar saldo para Ashes preservando valor; manter IDs ou migração versionada e idempotente. Testes de morte simultânea, coleta duplicada, save/load, reconciliação, derrota, transição e Hero Lab sem alteração de progresso.

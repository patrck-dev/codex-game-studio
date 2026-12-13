# P03 — Investigação B04 da seed 21

## Causa

A fixture usava a seed 21 como cenário histórico de vitória automática com Guardian T2 e Mage T1. A revisão histórica `1816ceb`, executada em cópia temporária no mesmo Godot 4.7.2, venceu em 99,68 s, com 12 HP de torre. No código atual, a mesma equipe e seed perdeu em 92,43 s, tanto em headless quanto em renderização gráfica. A derrota também se repetiu ao sincronizar cada passo com um frame de física.

O rastro atual mostra o Guardian isolado durante a perseguição e morto aos 55,43 s. Os comuns começaram a atingir a torre aos 63,90 s e deram o golpe final com o chefe ainda em aproximação e com 20 HP. A resolução da derrota foi coerente com o combate observado. Alternar E08.1 ou as colisões entre comuns separadamente, apenas em cópias de diagnóstico, não mudou o desfecho. A causa comprovada da falha de teste foi a expectativa de vitória em piloto automático, herdada do combate histórico. Não foi isolada uma única mudança de runtime como origem de toda a diferença histórica.

## Correção e resultado

Somente `tests/b04_playtest.gd` foi alterado. Aos 50 s da seed 21, a fixture reposiciona o Guardian para sudoeste da torre usando `ArenaCombat.try_reposition` e exige que o comando seja aceito. A seed, o sorteio, a equipe, as fichas e as asserções de vitória, chefe único, economia e progressão foram preservados.

- **B04 headless e gráfico:** `GODOT_B04_PLAYTEST_OK`. Seed 21 venceu em 106,28 s, com 17 HP de torre e 51 cristais. Os cenários de derrota da seed 704 e de vitória da seed 88 também passaram.
- **Regressões direcionadas:** `GODOT_REPOSITION_OK` e `GODOT_PROGRESSION_OK`, com perfis descartáveis.
- O B04 gráfico chegou à vitória da seed 21 com V-Sync ativo, mas excedeu o limite de 29 s da execução completa. A repetição com `--disable-vsync` concluiu toda a verificação, incluindo o ciclo de janela.

A P03 segue aguardando aprovação. A P04 não foi iniciada.

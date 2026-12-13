# Ashen Souls · P01.2 — Evento de baixa lógica e deltas em memória

**Implementado e testado tecnicamente.** Playtest e aceite do desenvolvedor pendentes. P01.3 permanece por autorizar.

## Contrato implementado

`ArenaCombat.enemy_died(spawn_id, species_id, kind, context)` emite o ID da instância na arena, o ID estável da espécie, a categoria de `EnemySpecies.Kind` e o contexto de `ArenaCombat.Context`. Inscreva consumidores na instância de arena. O sinal usa o mesmo caminho de comuns e chefes em `_record_enemy_defeat`, após a autorização única de `RunProgress.record_kill`. Nenhuma autoria é exigida. Hits diretos, indiretos e em área convergem nos produtores de morte já existentes. O sinal anterior `enemy_defeated(int)` e sua seleção de baixas continuam disponíveis. O novo sinal é síncrono e independe do término do fade e da absorção. Os diagnósticos autônomos de benchmark e stress de fundação permanecem com eventos locais fora de `ArenaCombat`.

`RunProgress` preserva a deduplicação por instância e guarda deltas em `Dictionary[StringName, int]`. Cada arena nova começa vazia. Só RUN em execução e uma definição com `bestiary_eligible` incrementam o dicionário. São elegíveis as 30 espécies de comuns e os nove chefes oficiais quando forem implementados. O chefe provisório emite evento próprio, mantém sua recompensa e fica sem delta. Entidades especiais externas ao catálogo oficial começam inelegíveis. Hero Lab e os diagnósticos não produzem deltas permanentes. Despawn e remoção passam fora do caminho de baixa. A limpeza retira chefes da lista antes da depleção e o sinal tardio após encerramento não rende crédito.

`RunProgress.species_kill_snapshot()` devolve cópia defensiva. Na vitória e derrota, `RunResult.species_kills` recebe uma cópia independente. O fechamento conserva as baixas aceitas antes do resultado. A derrota ainda prevalece quando o chefe cai e a torre é destruída antes da resolução deferida da vitória. Cristais pendentes são reconciliados no encerramento, como antes. Nenhum campo novo é gravado no perfil. As políticas de abandono, crash, falha de escrita e commit transacional serão tratadas separadamente.

## Arquivos alterados

| Arquivo | Símbolo ou alteração |
| --- | --- |
| `scripts/combat/arena_combat.gd` | `enemy_died`, handlers de comuns e chefe, `_record_enemy_defeat` e cópia no encerramento. |
| `scripts/combat/run_progress.gd` | `record_kill`, contador legado de baixas, `species_kill_snapshot` e deltas. A deduplicação existente também protege o sinal em cenários de arena sem crédito legado. |
| `scripts/combat/run_result.gd` | Campo de resultado `species_kills`. |
| `scripts/combat/enemy_species.gd` e `data/enemies/species_catalog.tres` | Elegibilidade explícita nas 39 entradas de design. |
| `tests/progression.gd` e `tests/enemy_ai.gd` | Regressões focadas de evento, deltas, fechamento, duplicatas e isolamento. |

## Evidências de validação

Godot 4.7.2 headless, com dados e configuração em diretório temporário. Cada execução teve limite de 29 s. Ausência de build, exportação, benchmark prolongado e migração.

| Verificação | Resultado observado |
| --- | --- |
| Importação e abertura direta de `scenes/enemy.tscn` | Código 0 em ambas e sem a referência quebrada de `enemy.gd`. Correção anterior preservada. |
| Cena principal | Código 0, `GODOT_SMOKE_OK`. |
| Progressão | Código 0, `GODOT_PROGRESSION_OK`. Evento e cristal únicos mesmo com hit e registro repetidos. Duas baixas da mesma espécie e uma de outra, incluindo duas mortes em área. Despawn e limpeza sem contagem. Vitória com 50 baixas comuns e sem crédito do chefe. Derrota normal e simultânea preservaram os deltas e reconciliaram os cristais. Cópias foram alteradas nos testes sem afetar os contadores. Uma nova arena iniciou vazia. |
| IA E11, Hero Lab e diagnóstico | Código 0, `GODOT_ENEMY_AI_OK`. Colisão, E08.1, fade, drops, boss, área, cura, invocação, uma maestria e Survival. Deltas vazios no Lab e diagnóstico e save de fixture intacto após o Lab. Na primeira execução, o teste novo tentou ferir um inimigo ainda na aproximação, que é invulnerável. A fixture passou a atacar após marcar a entrada na arena, sem mudar o código de combate. |
| Cristais | Código 0, `GODOT_CRYSTALS_OK`. |
| Efeitos de morte | A execução headless sem FPS fixo falhou na verificação de duração da dissolução do herói. A repetição com `--fixed-fps 60`, correspondente ao relógio do teste, passou com código 0 e `GODOT_DEATH_EFFECTS_OK`. |

O pipeline de coleta, valores, probabilidades, economia, balanceamento, cenas de combate, animações, skills, catálogo de maestrias e save real ficaram preservados. O teste de área usa o caminho de dano em grupo e a regressão E11 também exercita áreas persistentes. A autoria da baixa e todas as combinações de ataque não foram testadas individualmente.

## Desempenho e playtest

O incremento faz acesso esperado O(1) por morte elegível, com uma cópia do mapa na entrega do resultado. O sinal usa os valores já disponíveis. Ausência de novos nós, timers, consultas físicas, varreduras, escrita e atualizações de UI por morte. O mapa preexistente de IDs usados na deduplicação também cobre baixas em cenários de arena compartilhada sem recompensa de run. Em stress com reposição contínua, observar crescimento desse mapa durante a sessão. FPS e memória não foram medidos nesta etapa.

No playtest, verificar sequência de várias baixas por área, coleta na porta da torre, derrota normal e retorno do Survival. Usar o Hero Lab para conferir fade e retomada do E08.1 sob carga comparável.

## P01.3 proposta

Preparar o encerramento versionado e idempotente em perfil de teste, consumindo a cópia dos deltas. Validar recibo, reexecução, recarga, backup e falha de escrita. Alinhar antes a política de abandono/crash e o momento do commit. Migração de saves reais e alterações de economia exigem autorização própria.

## Documentos consultados

- [operational-development-plan.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md) · `29b136f206bc5582bb1101573d5df618b88e6660`
- [bestiary-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/bestiary-system.md) · `019295d5d56925525b6782a16365d7f61e5d1650`
- [ashes-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/ashes-system.md) · `719c4a52c3ac9a15cb43a3a5aeed4463686957cb`
- [run-progression.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/run-progression.md) · `8387dcc2708a51ca9eebe9490d9d139af7ab4011`
- [enemy-system-2.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-system-2.md) · `be9855e5184e8861bc7001ef64c887894ff5663c`
- [enemy-catalog.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-catalog.md) · `812d5dbf8b39293b55f513bbe3f683fc4cd1be18`
- [p00-auditoria-tecnica.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p00-auditoria-tecnica.md) · `455a23c0c11e776eee32d4dec858efcb0e98bcca`
- [p01-1-catalogo-especies-contexto-sessao.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p01-1-catalogo-especies-contexto-sessao.md) · `116d72a51a3af1776ee9bbd93e8c4f1f14e6de0f`

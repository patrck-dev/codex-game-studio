# Ashen Souls · P00 — Auditoria técnica

**12/12/2026 · Auditoria concluída, aguardando aprovação.** P01 segue pendente. Foram examinados o checkout em `C:/GameDev/projects/ashen-souls`, HEAD `1816ceb`, e o trabalho local sobre ele (140 arquivos modificados, 4 removidos e 148 não rastreados na listagem detalhada). A runtime e os saves ficaram intactos.

A base de P01 pode aproveitar E11, a arena compartilhada e a sessão atual. Os pontos que condicionam a migração são o **drop de cristais ponderados ainda ativo**, a **ausência de identidade persistente de espécie** e o **save v3 sem histórico do preço pago por melhoria**. [Plano Operacional 1.0](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md) · [Master GDD 0.28](https://codex-game-studio.vercel.app/ashen-souls/)

## Estado atual, evidência e dependências

**Implementado** indica caminho funcional identificado no código. **Testado historicamente** indica resultado registrado na documentação local. **Planejado** indica design sem fluxo funcional identificado. **Divergente** indica diferença em relação ao design aprovado ou às instruções locais. Nesta etapa, a verificação foi estática e a inicialização do jogo ficou sem revalidação.

| Sistema | Implementação e arquivos | Lacuna, dependência ou risco |
| --- | --- | --- |
| Arquitetura, cenas e ferramentas | **Implementado.** `project.godot` declara 4.7, GL Compatibility, `scenes/session.tscn` e um autoload, `SettingsManager`. O binário configurado pelo Studio reportou Godot `4.7.2.stable.official.ed1daf0bf`. `GameSession` instancia `arena.tscn` ainda congelada na preparação. `AshenArena` calcula câmera e limites. `ArenaCombat` orquestra torre, heróis, grupo leve, boss, projéteis e coleta. Recursos são tipados em `data/`. `main.tscn` e `sprite_preview.tscn` são auxiliares. | **Divergência interna.** `scenes/enemy.tscn:3` ainda aponta para o removido `scripts/combat/enemy.gd`. A busca textual não encontrou consumidor da cena antiga no fluxo inspecionado. Abertura direta e validação de recursos merecem verificação. A menção a `CombatEnemy` em `docs/CONTEXT.md` antecede o checkout auditado. |
| E11, combate e colisão | **Implementado e testado historicamente.** `ArenaCombat._setup_wave_enemies` ativa colisão mútua e E08.1. `lightweight_enemy_group.gd` centraliza a lista de alvos e as buscas escalonadas (120 px a 5 Hz, retenção de alvo válido). `lightweight_enemy.gd` usa corpo cinemático de raio 7 px, três tentativas abaixo de 15% e espera escalonada de cerca de 200 ms. O ataque continua independente. Torre, comuns, heróis e boss usam layers 1–4. Áreas dão hits comuns e o chefe mantém fluxo próprio em `boss.gd`. | **Divergente.** A run sorteia índice de textura e usa perfil provisório compartilhado e stats de fase. As 30 fichas fixas, incluindo 21 Melee e 9 Ranged, e os pesos de ameaça dependem de catálogo e Director. Preservar o comportamento E11 ao introduzir IDs. |
| Sprites e morte visual | **Implementado e testado historicamente.** `Sprite2D` com `flip_h`, orientação preservada quando parado ou em deslocamento vertical. Heróis usam atlas e poses em `HeroAnimationPlayer`. Comuns usam sway/bob e frames Idle, Attack, Hit e Dead. `DeathEffects` guarda fades após a baixa lógica. O boss usa Skeleton tingido em `data/enemies/boss.tres`. | **Divergente das instruções locais.** AGENTS.md pede sprite estático e remoção visual imediata. O plano oficial pede preservação das animações durante a transição. Resolver essa diferença antes de qualquer intervenção visual. A aplicação de hits/casts dos heróis tem pontos sincronizados pelo relógio da animação. |
| Hero Lab | **Implementado e testado historicamente.** `GameSession.open_hero_lab` é debug-only, passa cópia de aquisições para outro `MasteryProgress` e cria uma arena temporária. `HeroLab._advance_lab_step` usa o simulador comum com relógio, pausa e passo próprios. Skill Test, Sandbox, Survival, stress, básico/skill forçados, toggles, fixtures individuais e `LabMetrics` dão controle experimental. `enemy_foundation_lab.gd` e `minimal_enemy_benchmark.gd` atendem diagnósticos. | A ausência de conexão ao commit da sessão e as flags `lab_mode`/`lab_survival` isolam progresso. Survival acumula resultados locais. Exportar JSON é ação explícita de diagnóstico. P01 deve tornar o contexto explícito e manter os resolvers compartilhados. |
| Morte, drop, coleta e progressão | **Implementado e testado historicamente.** `CombatHealth.take_damage` e `LightweightEnemy.take_damage` bloqueiam dano depois da morte. O grupo remove o comum da lista e emite a baixa. `ArenaCombat._record_enemy_defeat` usa `RunProgress.record_kill` para deduplicar por `spawn_id`, derrubar o pickup e emitir `enemy_defeated(int)`. Na run só a arena autoriza o drop. `CrystalCollection` sorteia e absorve cristais e `settle` reconcilia os pendentes antes do resultado. Despawn de comuns remove sem baixa. A limpeza de boss tira-o da lista antes de forçar depleção. | **Divergente.** Apesar do GDD registrar Ashes como recurso atual, este checkout usa cristais de 1/2/3/5 pontos, inclusive no boss provisório. O sinal de baixa contém ID transitório. **Planejados:** 1 Ashes por comum, Soul Bar e escolha/mira, XP, Hero Souls e Bestiary. Expiração de invocação reutiliza o caminho de remoção de herói. Diferenciar causa e categoria antes de novas recompensas. |
| Atributos, básicos, habilidades e modificadores | **Implementado e testado historicamente.** 14 classes e 14 chaves em cada JSON de ataques. `HeroLoadout._resolve` combina HP [4,7,9], ATK [2,3,4], especialidades e raridade +0/+1/+2 de HP/ATK. `MasteryProgress.effective_hero`, `apply_individual`, `MasteryUpgrade.apply_modifier` e `CombatHero` resolvem atributos e buffs. `HeroSkills` separa básico de skill, com cura, escudo, invocação, projéteis e áreas persistentes. Vida e dano usam floats. Recuperação de movimento de 0,5 s e limite atual de 25% em `CombatHero.set_skill_cdr`. | **Divergente.** A composição atual é distribuída, retém raridade e usa retorno de patrulha por raio (260 px), que a visão aprovada elimina. P02 precisa provar equivalência, precisão, ordem dos modificadores e caps antes da mudança. **Planejados:** XP coletiva, níveis 1–5, cura e despertar (P06). |
| Hordas, boss e estados | **Implementado e testado historicamente.** `GameSession.Phase` tem MENU, PREPARATION, COMBAT e RESULTS. `RunProgress.Outcome` tem ACTIVE, VICTORY e DEFEAT. `ArenaCombat._advance_spawns` faz spawns externos a cada 2,10/1,45 s conforme fase. Limiares de 20/50 pontos ponderados elevam a horda e chamam o único boss. Spawns regulares cessam. Vitória é deferida e depende de torre viva. `run_pause.gd` fornece pausa e saída. | **Divergente.** Vitória atual pelo boss provisório. **Planejados:** cinco Depths contínuas com 240 s de horda cada, Threat Budget, relógios separados, transições, estados de escolha/mira, oito chefes, baús e Demon Lord. Mecânicas do Demon Lord aguardam especificação própria. |
| Economia e recrutamento | **Implementado e testado historicamente.** `ShopStock` começa com 5 moedas e duas ofertas Common, chega a 20 e 4/4/2. `data/packs/` tem 3/5/7. `PackPool` sorteia tier (85/15/0, 30/60/10, 10/40/50), classe, raridade e usa bônus comprados. `GameSession.start_preparation/open_pack/launch_combat` fixa resultados, salva revelação e exige abertura antes de lutar. `HeroCollection` registra 42 variantes. | **Divergente.** Soul Contracts exigem tier exato, uma unidade, sem raridade individual e reencarnação automática. Cartas e baús reutilizarão o recrutamento sem moedas. Preservar compra única, estoques, RNG, reservas e preparação congelada. |
| Mastery Tree e 56 compras individuais | **Implementado e testado historicamente.** `data/mastery/tree.tres` tem 89 IDs únicos (33 globais + 56 individuais). `MasteryCatalog` valida referências, grafo e geometria. `MasteryProgress` calcula efeitos, revelação e gates de 4 compras em 2 classes do tier anterior. Lab e run compartilham resolução. O registro E10 descreve 7 alterações de efeito e 49 preservações. | **Divergente.** Design prevê 42 globais, custo 9.905 Ashes, e 70 individuais, custo 553 Hero Souls. As primeiras 56 coincidem por ID. P02 precisa validar efeitos antes de mudar composição. P09 muda topologia, com 14 novos nós e abertura após despertar para novas compras. Os slots de relíquia dependem da P11. |
| Save e progresso | **Implementado e testado historicamente.** `ProgressSave` lê v2/v3, limita tamanho a 64 KiB e usa temporário, `.bak` e rename. `GameSession._restore_snapshot` valida e restaura loja, catálogo, coleção e reserva. `.pre-v3` preserva a primeira origem migrada. Crash restaura a reserva paga/revelada para recomeçar. Abandono renova a loja sem pagar o combate. | **Divergente da intenção P01.** `CONNECT_ONE_SHOT`, a fase COMBAT e a gravação do ciclo seguinte protegem o caminho normal. `_save_and_notify` mantém estado em memória se a escrita falhar e reporta aviso. Falta recibo persistente para reaplicar ou reconciliar encerramento. Ausência de custos históricos e de baixas por espécie no perfil. |
| UI, navegação, display e localização | **Implementado e testado historicamente.** `session_screen.gd`, `iron_shop.gd`, `hero_codex.gd`, `mastery_tree_view.gd`, pausa e resultados. `AshenSettings` guarda Display, com validação/reversão em 15 s, Borderless padrão, F11, canvas expand 1280×720 e Smooth. F2/F3/F4 expõem inspeção, FPS e IA. | **Divergente.** UI apresenta variantes, pacotes e cristais. Textos estão embutidos em cenas, scripts e dados. P01 adiciona chaves en/pt-BR com fallback en. P13 integra todos os fluxos e 12 idiomas. A demo inclui valores ilustrativos de slots, raridade, custos e numeração de Soul Bar. [Interface Lab](https://codex-game-studio.vercel.app/ashen-souls/ui-demo/) |

**Status de aceite E11.** O GDD registra aprovação do desenvolvedor em 12/12. O `docs/TASKS.md` ainda descreve playtest final pendente para E11 e registra aceite anterior de E09/E10. A P00 registra ambos. A aprovação histórica não certifica um checkout com alterações locais. Cartas, eventos, relíquias e Bestiary completo permanecem planejados. [TASKS.md](#verificações-executadas-e-limites) · [CONTEXT.md](#verificações-executadas-e-limites)

## IDs persistentes e esquema

- **Classes.** As 14 chaves da tabela abaixo identificam `drawn`, configs e os dois JSON de combate. O leitor atual aceita `tank → guardian` em `drawn`.
- **33 compras globais.** `capacity_1…capacity_7`, `offer_1…offer_8`, `tower_atk`, `tower_atk_spd`, `tower_hp`, `heroes_atk`, `heroes_reach`, `heroes_move`, `heroes_projectile_speed`, `heroes_hp`, `drag_1…drag_4`, `common_tier_5`, `common_tier_10`, `rare_tier_5`, `rare_tier_10`, `epic_tier_5`, `epic_tier_10`.
- **Reserva e coleção.** Tipo de pacote Common/Rare/Epic = 0/1/2. Raridade individual é outro enum 0/1/2 e legado −1. Chaves de coleção, novidades e descobertas de ciclo usam `classe/raridade`. `run_id` é ciclo, `bought` é índice da oferta em ordem de compra, `opened` indexa slots em `drawn`, e `rarities` é paralelo a `drawn`. `seed` é inteiro sem sinal de 32 bits. `draw_state` é string decimal. A restauração converte layout 0 via `[0,1,2,5,3,4,6,7,8,9]`.
- **Espécies.** `spawn_id` é transitório e não identifica a espécie. Os 30 PNG na raiz de `assets/runtime/enemies/` passaram pela checagem de cabeçalho (160×160, esperado para a grade 2×2). Seus nomes são candidatos a mapeamento explícito, com os nove chefes de design reservados no catálogo e um ID provisório separado para o boss atual. Candidatos de comuns: `bone_spider`, `branch_golem`, `coffin_slug`, `crystal_beast`, `cursed_scarecrow`, `evil_treant`, `frost_wraith`, `goblin_archer`, `goblin_assassin`, `goblin_mage`, `goblin_warrior`, `headless_warrior`, `kobold_archer`, `lantern_wraith`, `mushroom_monster`, `orc_warrior`, `plague_doctor`, `purple_insect_demon`, `skeletal_bishop`, `skeleton_butcher`, `skeleton_chain_whipper`, `skeleton_crawler`, `skeleton_dagger_thrower`, `skeleton_warrior`, `skull_crab`, `sorcerer`, `spectral_jellyfish`, `spiked_toad`, `undead_hound`, `werewolf`.
- **Display.** `user://ashen-souls-settings.cfg`, seção `display`, chaves `mode` (0 Windowed, 1 Borderless, 2 Fullscreen) e `resolution`.

### 56 IDs de maestria individual

Conferência estática com a especificação Hero Soul Mastery encontrou as 56 primeiras compras pelos mesmos IDs. A conferência de IDs é distinta da verificação dos efeitos em execução.

| Classe | IDs em ordem |
| --- | --- |
| knight | `hero.knight.iron_constitution`, `hero.knight.sword_mastery`, `hero.knight.wide_slash`, `hero.knight.cleave_mastery` |
| archer | `hero.archer.eagle_eye`, `hero.archer.swift_arrows`, `hero.archer.rapid_fire`, `hero.archer.deadly_precision` |
| mage | `hero.mage.arcane_knowledge`, `hero.mage.mana_flow`, `hero.mage.lingering_magic`, `hero.mage.arcane_empowerment` |
| assassin | `hero.assassin.shadow_step`, `hero.assassin.quick_hands`, `hero.assassin.sharpened_daggers`, `hero.assassin.relentless_assassin` |
| guardian | `hero.guardian.heavy_armor`, `hero.guardian.heavy_impact`, `hero.guardian.shield_expansion`, `hero.guardian.reinforced_shield` |
| barbarian | `hero.barbarian.brute_strength`, `hero.barbarian.blood_rush`, `hero.barbarian.expanded_whirlwind`, `hero.barbarian.furious_cleave` |
| cleric | `hero.cleric.sacred_protection`, `hero.cleric.greater_blessing`, `hero.cleric.divine_reach`, `hero.cleric.holy_empowerment` |
| firemage | `hero.firemage.flame_mastery`, `hero.firemage.burning_embers`, `hero.firemage.greater_explosion`, `hero.firemage.infernal_blast` |
| bard | `hero.bard.resonance`, `hero.bard.echoing_anthem`, `hero.bard.lasting_melody`, `hero.bard.song_of_war` |
| paladin | `hero.paladin.divine_armor`, `hero.paladin.sacred_blade`, `hero.paladin.radiant_judgment`, `hero.paladin.divine_aegis` |
| lancer | `hero.lancer.swift_advance`, `hero.lancer.piercing_spear`, `hero.lancer.wide_thrust`, `hero.lancer.lance_mastery` |
| druid | `hero.druid.natural_vitality`, `hero.druid.thorn_expansion`, `hero.druid.grasp_of_nature`, `hero.druid.ancient_roots` |
| necromancer | `hero.necromancer.shadow_power`, `hero.necromancer.dark_reach`, `hero.necromancer.reinforced_bones`, `hero.necromancer.undead_mastery` |
| alchemist | `hero.alchemist.light_equipment`, `hero.alchemist.volatile_mixture`, `hero.alchemist.concentrated_acid`, `hero.alchemist.advanced_corrosion` |

### Saves sintéticos

`user://ashen-souls-progress-v2.json` é o mesmo caminho para v2 e v3. Exemplo de loja inicial em v2 e exemplo de v3 com uma reserva revelada. Nenhum save real foi consultado.

```json
{"version":2,"shop_layout":0,"mastery":0,"acquired":[],"coins":5,"bought":[],"seed":0,"drawn":[],"opened":[]}
```

```json
{
  "version":3,"shop_layout":1,"mastery":0,"acquired":[],
  "coins":2,"bought":[0],"seed":704,"draw_state":"",
  "drawn":["knight"],"opened":[0],"rarities":[0],
  "collection":{"knight/0":1},"unread":["knight/0"],
  "best_level":0,"run_id":1,"run_discoveries":["knight/0"]
}
```

## Estratégia proposta para preservação e migração

| Item | Proposta e risco a controlar |
| --- | --- |
| Saldo legado e compras compatíveis | Preservar o saldo e a unidade originais no leitor. Aprovar a conversão para Ashes. Mapear Reservas e Ofertas pela posição e pelo direito concedido. Para torre, heróis e drag, comparar efeitos antes de converter, representando direitos legados até validar equivalência sem duplicação. |
| Refund das seis chances de tier | Hoje `*_tier_5` custa 10, `*_tier_10` custa 20, total de tabela 90. O v3 guarda apenas IDs adquiridos e saldo. Verificar o preço nas revisões historicamente elegíveis antes de pagar em Ashes. Montar recibo de restituição por ID na mesma transação que o saldo. Preço não comprovado exige decisão explícita. |
| 56 compras de classe | Preservar IDs, efeitos e aquisições mesmo sem despertar e sem cobrar Hero Souls por elas. Novas compras usam despertar real e cadeia I–V. Validar a origem de casos fora da ordem ou com gates antigos antes de remover os gates atuais. |
| Contratos e raridade | Preservar reservas pagas, ordem, seed, classe resolvida, revelação e histórico. Proposta para P04/P09: consumir reservas já emitidas pelo adaptador legado com a ficha resolvida, aplicar tier exato a contratos novos e decidir o destino de reservas ainda sem sorteio. Manter coleção de variantes como histórico, com visão agregada por classe. Sem inferir despertar ou traduzir `best_level` legado diretamente para Depth. |
| Encerramento, crash e abandono | Proposta para aprovação: manter zero crédito parcial de combate ao abandonar ou após crash, com reposição ou retomada da reserva conforme o fluxo atual. Creditar vitória/derrota normal uma única vez. Definir a ordem da morte, coleta e encerramento e manter precedência de derrota. Cobrir chefe e torre no mesmo tick, múltiplas baixas, repetição de resultado e falha de escrita terminal. |
| Versionamento, backup e atomicidade | Usar perfil descartável. Montar snapshot candidato validado com recibo de encerramento, versão de migração, deltas, saldo e próximo ciclo. Preservar backup legível e testar recarga, falha de rename, retry, versão desconhecida e backup. A operação atual faz cópia e rename separados. O limite de 64 KiB precisa de regressão. Inicializar Bestiary em zero quando faltar histórico comprovável. |
| Regressão E11 | Integrar evento após a baixa lógica e deduplicação existente. Manter as mesmas colisões, seleção de alvo, cadências, projéteis e áreas. Evitar eventos de despawn ou debug reconhecidos como morte, drop duplicado, escrita por baixa e qualquer progresso real pelo Lab. |

## Baseline de desempenho

| Evidência histórica | Carga | Resultado registrado |
| --- | --- | --- |
| Cerco legado, 1080p, 60 s | 200 | 11,28 FPS, P95 137,5 ms. Houve concorrência parcial com suíte headless. |
| Combate legado, 20 s | 500 → 474 | 4,68 FPS, P95 263,0 ms, cinco skills no recorte. A equipe caiu e houve cerco subsequente. |
| Experimento de bloqueio anterior ao E11, cerco, 1080p, 8 s | 500 | 3,72 → 7,19 FPS, P95 331,7 → 171,6 ms. Cerca de 86% menos chamadas de movimento por segundo simulado. |
| QA Display, 1280×720, 120 frames, RX 580 | Run 197–200, Lab 200 | Run média/P95 de 43,04/57,03 ms. Lab 53,49/62,29 ms. |
| Relatos manuais E01/E04/E08.1 | Cenários de fases específicas | E01/E04 registraram relato de 1.000 a 60 FPS, com quedas pontuais em E04. E08.1 relata 60 FPS na maior parte do teste. Sem série comparável ao combate completo E11. |
| Meta de E11 | 500 comuns simultâneos em combate completo | 60 FPS, orçamento de 16,67 ms por quadro. **Sem medição controlada equivalente documentada.** 1.000 é desejável e o cap segue em aberto. |

Para medir após aprovação, reproduzir em **Hero Lab → Performance → Combate com inimigos comuns**. Fixar seed 704, hardware, build, resolução, VSync, formação e equipe em 1×. Manter colisão e E08.1, ataque da torre, básicos, skills, projéteis, áreas e drops ativos. Registrar FPS, média/P95/P99 de frame time, duração, vivos e heróis ativos, tempo simulado, draw calls e tentativas de movimento. Rodar 100, 200 e 500 com reposição, identificando separadamente períodos de combate e cerco. [Desempenho P01](#verificações-executadas-e-limites) · [P02](#verificações-executadas-e-limites) · [P03](#verificações-executadas-e-limites) · [Display e E11](#verificações-executadas-e-limites) · [Hero Lab](#verificações-executadas-e-limites)

## P01 proposta, após aprovação

| Incremento | Arquivos mínimos previstos | Aceite |
| --- | --- | --- |
| 1. Identidade e contexto | Novo recurso de catálogo em `data/enemies/` e tipo associado em `scripts/combat/`. `lightweight_enemy_group.gd`, `lightweight_enemy.gd`, `enemy_config.gd` e config do boss para propagar IDs. `arena_combat.gd`, `game_session.gd` e `hero_lab.gd` para contexto Run/Lab/diagnóstico. | Entidade recebe identidade estável antes do registro, independente de idioma, sprite e índice. Mesma seleção visual, stats, cadência e colisão legada. |
| 2. Baixa única e deltas | `arena_combat.gd`, `run_progress.gd`, `run_result.gd` e consumidor em `game_session.gd`. | Reusar deduplicação para produzir evento com espécie e instância. Acumular delta por espécie em memória, zero por despawn e sem escrita por baixa. Preservar drop legado durante a fundação e preparar contrato reutilizável para recompensa futura. |
| 3. Commit de encerramento em perfil de teste | `progress_save.gd`, `game_session.gd` e fixtures de curta duração nos testes de sessão, santuário e E11. | Simular recarga, v2/v3, retry, falha de escrita, backup, derrota simultânea e isolamento. Publicar com recibo e próximo ciclo no mesmo snapshot. Operar com perfil descartável até aprovação da política e do mapa. |
| 4. Localização inicial | `project.godot`, novo recurso de tradução e consumidor mínimo em `session_screen.gd` ou equivalente. | Validar en e pt-BR, fallback en e mapeamento do locale efetivo da Godot. Identidade de conteúdo independente das chaves visíveis. |

A primeira subtarefa proposta é **catálogo de espécie e contexto de sessão**. Política de abandono/crash, precedência e estratégia de gravação condicionam a habilitação do commit persistente. Resolver de atributos, Director, contratos, Ashes, árvore e UX completa seguem nas etapas próprias. Alvos de teste reaproveitáveis incluem `tests/enemy_ai.gd`, `tests/progression.gd`, `tests/crystals.gd`, `tests/hero_skills.gd`, `tests/mastery_runs.gd`, `tests/mastery.gd`, `tests/sanctuary.gd` e `tests/display_settings.gd`.

## Verificações executadas e limites

- Lidos os documentos iniciais locais, `.studio-path` e `AGENTS.md` do Studio. O comando `--version` confirmou o executável configurado. A checagem estática usou o Python do Studio após o alias do PATH falhar.
- Conferidos caminhos `res://` declarados nos `.tscn` e `.tres`, com uma referência ausente. Conferidos cabeçalhos PNG, sintaxe e chaves dos catálogos de ataque e identidade dos 89 nós de maestria.
- `tools/validate.py` oferece importação, inicialização com `GODOT_SMOKE_OK` e verificações de arena, combate, progressão, E11, skills, maestrias, Santuário, movimento e display. `--test-input` atende à demonstração legada. A P00 não executou suite de gameplay, editor, build, exportação, migração, inspeção gráfica do runtime ou medição de FPS. O relatório foi publicado no repositório de documentação.

## Revisões oficiais consultadas

A publicação web não abriu pela ferramenta de navegação. Foram recuperados os arquivos oficiais pelo conector GitHub, inclusive o HTML versionado da demo. A navegação visual publicada ficou sem verificação.

| Documento | SHA do arquivo |
| --- | --- |
| [Master GDD 0.28](https://codex-game-studio.vercel.app/ashen-souls/) | `74a5d8fc89073e6f8e03cde893dbc2193e3ac1b1` |
| [Plano Operacional 1.0](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md) | `29b136f206bc5582bb1101573d5df618b88e6660` |
| [Interface Lab](https://codex-game-studio.vercel.app/ashen-souls/ui-demo/) | `d9bbe0f124ea7ee5674496939fb9ee0898152129` |
| [enemy-system-2.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-system-2.md) | `be9855e5184e8861bc7001ef64c887894ff5663c` |
| [enemy-catalog.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-catalog.md) | `812d5dbf8b39293b55f513bbe3f683fc4cd1be18` |
| [ashes-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/ashes-system.md) | `719c4a52c3ac9a15cb43a3a5aeed4463686957cb` |
| [bestiary-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/bestiary-system.md) | `019295d5d56925525b6782a16365d7f61e5d1650` |
| [localization.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/localization.md) | `ee86895ff13e16115dbd7e753ae756a1508c9a39` |
| [run-progression.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/run-progression.md) | `8387dcc2708a51ca9eebe9490d9d139af7ab4011` |
| [mastery-tree.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/mastery-tree.md) | `f28fc7c410190709aa2c5166e56baac2d767fbaa` |
| [hero-soul-mastery.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-soul-mastery.md) | `6cd2708046faffea101e71c3128d44daeabefe7b` |
| [hero-progression.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-progression.md) | `7a526bc7835e8ad856dd9043e96a23a7be242b88` |
| [hero-skills.html](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-skills.html) | `5b2fc90f352ce17bdd2a7fa5e620774d2c11a3dd` |
| [hero-basic-attacks.html](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-basic-attacks.html) | `8ac9719e5d553717d243fd258006f42746d55f4f` |
| [damage-area-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/damage-area-system.md) | `1ca31b40011d538df7f854be8f4a6458b0b5349f` |
| [boss-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/boss-system.md) | `880be30576512d0ead55aad90f65e4a4f501c75e` |
| [soul-contracts.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/soul-contracts.md) | `6dfe6e5eb4fbffd9f4fd2c0b0f7509a0bc050093` |
| [sanctuary-ux-ui.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/sanctuary-ux-ui.md) | `fc6ac957030d373a17c81d6964e6b7f4d2325d8a` |
| [display-rendering.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/display-rendering.md) | `de634f8696666d7eb0016d5fb2713c7322ca6d48` |
| [roguelike-cards.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/roguelike-cards.md) | `8aded5812ba726fb7ab986963a6aeb1b712a5fc3` |
| [world-events.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/world-events.md) | `19b01c0a9e0e5d41e535308b39f3f636dfb38487` |
| [relic-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relic-system.md) | `b68752afc04a6a625dbc8de54927ae717095cfd2` |
| [hero-animations.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-animations.md) | `ceda5430eef2a58017d8ced3b14ea53f0b45ae97` |
| [enemy-animations.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-animations.md) | `5722485fb322f5ebca461aa199400d1c931f92ab` |
| [hero-masteries.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-masteries.md) | `7cf6483c64a512f621d13a3e611287ed7570df28` |
| [horde-performance-plan.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/horde-performance-plan.md) | `2afbefe7bf0436d611f69893767dab7188b7f93c` |

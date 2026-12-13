# Ashen Souls · P01.1 — Catálogo de espécies e contexto de sessão

**Implementado e testado tecnicamente.** Playtest visual e aprovação do desenvolvedor pendentes. Checkout Godot com HEAD `1816ceb` e alterações locais preexistentes. A publicação deste relatório ocorreu no repositório de documentação.

## Implementação

- `data/enemies/species_catalog.tres`, `EnemySpeciesCatalog` e `EnemySpecies` definem 40 entradas compartilhadas. Os campos são ID, categoria, implementação atual e spritesheet legado quando aplicável. A categoria `EVENT_SPECIAL` está reservada para eventos. As 30 espécies comuns usam o mesmo perfil E11 e o status `LIGHTWEIGHT_E11`. Os nove chefes de design têm status `CATALOG_ONLY`. `provisional_skeleton_boss` identifica somente o chefe atual.
- `lightweight_enemy_group.gd` usa a ordem legada das 30 texturas no pool explícito. O sorteio continua escolhendo o mesmo índice com o mesmo RNG. `LightweightEnemy.configure` recebe a definição antes de o inimigo entrar na arena. Isso cobre geração de hordas, população de diagnóstico e reposição. `CombatBoss.configure` associa a entrada provisória ao chefe já existente. ID e apresentação são dados distintos. O Minimal Benchmark continua usando representações diagnósticas legadas, sem novas entidades de combate.
- `ArenaCombat.session_context()` expõe RUN, HERO_LAB, DIAGNOSTIC ou INACTIVE. `allows_profile_progress()` só sinaliza autorização durante uma partida RUN em execução. `GameSession.launch_combat` seleciona RUN na partida normal e DIAGNOSTIC no smoke. Skill Test, Sandbox e Survival usam HERO_LAB. Stress com comuns, stress de área, Minimal Benchmark e arena autônoma usam DIAGNOSTIC. Durante preparação, depois do encerramento e após a remoção da árvore, retorna INACTIVE. O contrato fica disponível para consumidores futuros. A política atual de crédito, coleta e persistência continua nos pontos existentes.
- `tests/enemy_ai.gd` ganhou verificações de duplicatas, tamanho e ordem dos sprites, classificação do catálogo, associação nos spawns e ciclo de vida dos contextos. A importação gerou os dois arquivos `.gd.uid` para os novos scripts de recurso.

## Inventário

**Comuns no pool legado, na ordem de sorteio.** `bone_spider`, `branch_golem`, `coffin_slug`, `crystal_beast`, `cursed_scarecrow`, `evil_treant`, `frost_wraith`, `goblin_archer`, `goblin_assassin`, `goblin_mage`, `goblin_warrior`, `headless_warrior`, `kobold_archer`, `lantern_wraith`, `mushroom_monster`, `orc_warrior`, `plague_doctor`, `purple_insect_demon`, `skeletal_bishop`, `skeleton_butcher`, `skeleton_chain_whipper`, `skeleton_crawler`, `skeleton_dagger_thrower`, `skeleton_warrior`, `skull_crab`, `sorcerer`, `spectral_jellyfish`, `spiked_toad`, `undead_hound`, `werewolf`.

**Chefes de design catalogados.** `varkhan`, `ghorvak`, `morghast`, `zyrax`, `dolmorr`, `nethrion`, `aureth`, `thal_zerath`, `demon_lord`.

**Chefe de teste em uso.** `provisional_skeleton_boss`, com a aparência e regras já existentes.

## Validação e preservação

| Verificação | Resultado observado |
| --- | --- |
| Godot 4.7.2 · `--headless --editor --import` | Código 0. Registrou a referência ausente `res://scripts/combat/enemy.gd` já identificada em P00, além do aviso de plugin de debugger. |
| `--headless --quit-after 120 -- --studio-validate` | Código 0 e `GODOT_SMOKE_OK`. |
| `--headless --script res://tests/enemy_ai.gd` | Código 0 e `GODOT_ENEMY_AI_OK`. Testou os 40 IDs únicos, ordem legada, spawn por seed, boss provisório, Survival, troca Lab/diagnóstico, preparação, batalha e encerramento. Reexecutou colisão e retomada E08.1, fade e drop único, áreas, cura, invocação, efeito de maestria em partida e comparação do save de teste antes e depois do Lab. |
| Inspeção estática | Revisão do diff dos pontos alterados. O jogo continua usando os mesmos stats, máscaras, cadências, animações, básicos, skills, recompensas e economia no código. Dados da Mastery Tree e assets de origem seguem preservados. |

As três execuções usaram limite de 29 s cada e perfil temporário para os diretórios de dados e configuração. O teste de save gravou fixture nesse perfil. Nenhum save real foi lido ou migrado. Build, exportação e benchmark ficaram fora da execução. A regressão focada cobre uma amostra dos efeitos de maestria. As 56 compras não foram exercitadas individualmente nesta subtarefa.

**Desempenho.** Cada inimigo recebe uma referência de recurso compartilhado na configuração. O catálogo é carregado como dependência da cena, com possível antecipação do custo de carregamento das texturas. O pool continua indexado e a identidade não exige trabalho por quadro. Nenhum nó, timer, consulta física ou acesso novo a disco foi adicionado ao loop. FPS não medido nesta entrega.

**Pendências.** A cena antiga com script ausente permanece registrada. Os novos IDs são uma escolha de implementação explícita e não inferem identidade a partir de localização, caminho ou índice. Validar manualmente Batalhar com seed/equipe comparáveis, a apresentação do boss e dos comuns e o retorno entre Survival e diagnóstico. A aprovação do desenvolvedor encerra o gate da P01.1.

## Próxima subtarefa proposta

**P01.2 · Evento de baixa lógica e deltas em memória.** Usar o ponto deduplicado existente em `ArenaCombat` para produzir identidade de instância e espécie, com exclusão de despawn e autorização pelo contexto. Exercitar baixa direta e em área, boss, duplicação e Lab. Preservar cristais e economia. Persistência de deltas, migração e mudanças de recompensas ficam para etapas autorizadas separadamente.

## Documentos consultados

- [enemy-catalog.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-catalog.md) · `812d5dbf8b39293b55f513bbe3f683fc4cd1be18`
- [enemy-system-2.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-system-2.md) · `be9855e5184e8861bc7001ef64c887894ff5663c`
- [bestiary-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/bestiary-system.md) · `019295d5d56925525b6782a16365d7f61e5d1650`
- [run-progression.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/run-progression.md) · `8387dcc2708a51ca9eebe9490d9d139af7ab4011`
- [localization.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/localization.md) · `ee86895ff13e16115dbd7e753ae756a1508c9a39`
- [operational-development-plan.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md) · `29b136f206bc5582bb1101573d5df618b88e6660`
- [p00-auditoria-tecnica.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p00-auditoria-tecnica.md) · `455a23c0c11e776eee32d4dec858efcb0e98bcca`

# Ashen Souls — Card Showroom / Catálogo bilíngue

15/12/2026 · 48 cartas · [Galeria](index.html) · [Dados JSON](catalog.json) · [Regras oficiais](../roguelike-cards.md) · [Atlas](../card-illustrations.md).

Este catálogo registra os textos de apresentação e a baseline de design; não comprova runtime. O HTML lê `catalog.json` diretamente. Em cada revisão, atualizar JSON e esta tabela na mesma alteração, mantendo `roguelike-cards.md` coerente. Chaves de showroom não são necessariamente IDs internos. Descrições são baseline sem modificadores. Passivas acumulam linearmente durante a run e afetam heróis elegíveis presentes/futuros. World Events não pertencem ao catálogo. Time Distortion permanece pendente de aceite.

## Offensive / Ofensiva (7)

| Chave | English | Português | Description EN | Descrição PT-BR | Baseline técnica | Arte | Cap |
|---|---|---|---|---|---|---|---|
| meteor-shower | Meteor Shower | Chuva de Meteoros | Calls down 8 meteors at random locations, 0.75s apart. | Invoca 8 meteoros em locais aleatórios, com intervalo de 0,75s. | 8 impacts; interval 0.75s; first at t=0, last at 5.25s (preview); 5 damage per impact; horizontal radius 100 px; overlap allowed. | images/cards-illustrations.png #0 | — |
| thunderstrike | Thunderstrike | Golpe Trovejante | Strikes random locations across the battlefield with lightning for 7s. | Invoca raios em locais aleatórios do campo de batalha durante 7s. | Random valid locations; duration 7s; retain current damage and radius; proposed interval 1s pending confirmation. | images/cards-illustrations.png #1 | — |
| fire-tornado | Fire Tornado | Tornado de Fogo | Summons a fiery tornado that chases nearby enemies, dealing 3 damage every 0.4s for 5s. | Invoca um tornado de fogo que persegue inimigos próximos, causando 3 de dano a cada 0,4s durante 5s. | Spawn at enemy nearest tower; chase nearest enemies; 3 damage/0.4s for 5s; proposed speed 30 px/s, horizontal radius 60 px, retarget 0.5s (pending); moving area. | images/cards-illustrations.png #2 | — |
| freeze | Freeze | Congelamento | Freezes enemies around the tower for 5s, causing them to take 20% more damage. | Congela os inimigos ao redor da torre durante 5s, fazendo com que recebam 20% a mais de dano. | Unchanged; horizontal radius 200 px; common enemies present on activation; no bosses; movement blocked, attacks unchanged; refresh, no stacking. VFX at tower base; light blue ground ellipse fades. | images/cards-illustrations.png #3 | — |
| black-hole | Black Hole | Buraco Negro | Creates a black hole that pulls nearby enemies in, dealing damage every 0.5s for 8s. | Cria um buraco negro que atrai inimigos próximos, causando dano a cada 0,5s durante 8s. | Horizontal radius 160 px; 0.75 damage every 0.5s; 16 pulses; pull slower than current runtime (proposed 30% reduction, pending); minimum radius 12 px; bosses take damage but are not pulled. VFX scales in and out. | images/cards-illustrations.png #4 | — |
| skeleton-army | Skeleton Army | Exército de Esqueletos | Summons 6 skeletons around the tower to fight alongside your heroes. | Invoca 6 esqueletos ao redor da torre para lutar ao lado dos seus heróis. | Six evenly spaced valid spawn points around tower; one shared Necromancer skeleton per summon VFX; rear two portals and units behind tower, other four in front according to ground position. Autonomous nearest-enemy pursuit and melee attack. Same unit, attributes and lifetime as Necromancer; not a hero. Shared animation specification in hero-animations.md. | images/cards-illustrations.png #5 | — |
| time-distortion | Time Distortion | Distorção Temporal | Stops time for regular enemies and (almost) for bosses for 7s. | Pausa o tempo dos inimigos comuns e (quase) dos chefes durante 7s. | Global; 7s; preserve current runtime: commons 5 px/s, bosses 15% movement; block new attacks, suspend ongoing boss skills, projectiles already in flight continue; allies unaffected. Preview: clock VFX above tower with 1s remaining; runtime VFX timing revision documented separately. | images/cards-illustrations.png #30 | — |

## Support / Suporte (6)

| Chave | English | Português | Description EN | Descrição PT-BR | Baseline técnica | Arte | Cap |
|---|---|---|---|---|---|---|---|
| divine-healing | Divine Healing | Cura Divina | All living heroes recover 10% of their Max HP every second for 10 seconds. | Todos os heróis vivos recuperam 10% do HP máximo por segundo durante 10 segundos. | Global; 10 pulses; no resurrection. | images/cards-illustrations.png #6 | — |
| sacred-ground | Sacred Ground | Solo Sagrado | Fully heals all heroes within an area centered on the largest group of wounded heroes. | Restaura completamente o HP dos heróis em uma área centrada na maior concentração de heróis feridos. | Instant; radius 100 px; tie: largest total proportional HP deficit. | images/cards-illustrations.png #7 | — |
| battle-fury | Battle Fury | Fúria de Batalha | All living heroes gain +30% ATK and +20% ATK SPD for 10 seconds. | Todos os heróis vivos recebem +30% ATK e +20% ATK SPD durante 10 segundos. | Global; refresh duration; no Skill CDR change. | images/cards-illustrations.png #8 | — |
| guardians-blessing | Guardian's Blessing | Bênção do Guardião | Grants all living heroes 40% damage reduction for 8 seconds. | Concede 40% de redução de dano a todos os heróis vivos durante 8 segundos. | Global; 40 percentage points subject to existing 60% total cap; refresh. | images/cards-illustrations.png #9 | — |
| tower-restoration | Tower Restoration | Restauração da Torre | Instantly restores 30% of the tower's Max HP. | Restaura instantaneamente 30% do HP máximo da torre. | Instant; capped at max HP; no revival. | images/cards-illustrations.png #10 | — |
| arcane-renewal | Arcane Renewal | Renovação Arcana | Instantly recharges all living heroes' special abilities. | Recarrega instantaneamente as habilidades especiais de todos os heróis vivos. | Global; normal activation requirements remain. | images/cards-illustrations.png #11 | — |

## Hero Upgrade / Melhoria de Herói (12)

| Chave | English | Português | Description EN | Descrição PT-BR | Baseline técnica | Arte | Cap |
|---|---|---|---|---|---|---|---|
| vitality | Vitality | Vitalidade | Increases heroes' Max HP by 10%. | Aumenta o HP máximo dos heróis em 10%. | Preserve missing absolute HP. | images/cards-illustrations.png #12 | 5 |
| warriors-might | Warrior's Might | Poder do Guerreiro | Increases heroes' ATK by 10%. | Aumenta o ATK dos heróis em 10%. | — | images/cards-illustrations.png #13 | 5 |
| battle-tempo | Battle Tempo | Ritmo de Batalha | Increases heroes' basic attack speed by 10%. | Aumenta a velocidade de ataque básico dos heróis em 10%. | ATK SPD only. | images/cards-illustrations.png #14 | 5 |
| swift-souls | Swift Souls | Almas Velozes | Increases heroes' movement speed by 10%. | Aumenta a velocidade de movimento dos heróis em 10%. | — | images/cards-illustrations.png #15 | 3 |
| extended-reach | Extended Reach | Alcance Ampliado | Increases heroes' attack reach by 10%. | Aumenta o alcance de ataque dos heróis em 10%. | — | images/cards-illustrations.png #16 | 3 |
| arcane-mastery | Arcane Mastery | Maestria Arcana | Reduces heroes' special ability cooldowns by an additional 5 percentage points. | Aumenta a redução de recarga das habilidades especiais em 5 pontos percentuais. | Skill CDR cap 50%. | images/cards-illustrations.png #17 | 3 |
| soul-growth | Soul Growth | Crescimento da Alma | Increases shared XP received by heroes by 20%. | Aumenta a XP coletiva recebida pelos heróis em 20%. | — | images/cards-illustrations.png #18 | 3 |
| iron-will | Iron Will | Vontade de Ferro | Grants heroes an additional 5 percentage points of damage reduction. | Concede aos heróis 5 pontos percentuais adicionais de redução de dano. | Global cap 60%. | images/cards-illustrations.png #19 | 3 |
| vanguard | Vanguard | Vanguarda | Increases melee heroes' Max HP by 20%. | Aumenta o HP máximo dos heróis corpo a corpo em 20%. | — | images/cards-illustrations.png #20 | 2 |
| marksmans-focus | Marksman's Focus | Foco do Atirador | Increases ranged heroes' basic attack damage by 20%. | Aumenta o dano dos ataques básicos dos heróis à distância em 20%. | — | images/cards-illustrations.png #21 | 2 |
| sacred-devotion | Sacred Devotion | Devoção Sagrada | Increases healing provided by heroes' abilities by 20%. | Aumenta a cura proporcionada pelas habilidades dos heróis em 20%. | Hero abilities only. | images/cards-illustrations.png #22 | 2 |
| giant-slayer | Giant Slayer | Matador de Gigantes | Increases damage dealt by heroes to bosses by 15%. | Aumenta o dano causado pelos heróis contra chefes em 15%. | — | images/cards-illustrations.png #23 | 3 |

## Tower Upgrade / Melhoria da Torre (6)

| Chave | English | Português | Description EN | Descrição PT-BR | Baseline técnica | Arte | Cap |
|---|---|---|---|---|---|---|---|
| fortification | Fortification | Fortificação | Increases the tower's Max HP by 15%. | Aumenta o HP máximo da torre em 15%. | Preserve missing absolute HP. | images/cards-illustrations.png #24 | 5 |
| tower-might | Tower Might | Poder da Torre | Increases the tower's damage by 15%. | Aumenta o dano da torre em 15%. | — | images/cards-illustrations.png #25 | 5 |
| rapid-fire | Rapid Fire | Disparo Rápido | Increases the tower's attack speed by 10%. | Aumenta a velocidade de ataque da torre em 10%. | — | images/cards-illustrations.png #26 | 5 |
| watchtower | Watchtower | Torre de Vigia | Increases the tower's attack range by 10%. | Aumenta o alcance de ataque da torre em 10%. | — | images/cards-illustrations.png #27 | 3 |
| reinforced-walls | Reinforced Walls | Muralhas Reforçadas | Grants the tower an additional 5 percentage points of damage reduction. | Concede à torre 5 pontos percentuais adicionais de redução de dano. | Global cap 60%. | images/cards-illustrations.png #28 | 3 |
| sacred-repairs | Sacred Repairs | Reparos Sagrados | Regenerates 0.5% of the tower's Max HP every second. | Regenera 0,5% do HP máximo da torre por segundo. | Active simulation time. | images/cards-illustrations.png #29 | 2 |

## Recruitment / Recrutamento (14)

| Chave | English | Português | Description EN | Descrição PT-BR | Baseline técnica | Arte | Cap |
|---|---|---|---|---|---|---|---|
| reincarnate-knight | Reincarnate Knight | Reencarnar Cavaleiro | Reincarnates a Level 1 Knight to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Cavaleiro para lutar ao lado dos seus heróis. | Tier 1; XP 0; existing modifiers apply. | ../heroes/individual/knight.png | — |
| reincarnate-archer | Reincarnate Archer | Reencarnar Arqueiro | Reincarnates a Level 1 Archer to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Arqueiro para lutar ao lado dos seus heróis. | Tier 1; XP 0; existing modifiers apply. | ../heroes/individual/archer.png | — |
| reincarnate-mage | Reincarnate Mage | Reencarnar Mago | Reincarnates a Level 1 Mage to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Mago para lutar ao lado dos seus heróis. | Tier 1; XP 0; existing modifiers apply. | ../heroes/individual/mage.png | — |
| reincarnate-assassin | Reincarnate Assassin | Reencarnar Assassino | Reincarnates a Level 1 Assassin to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Assassino para lutar ao lado dos seus heróis. | Tier 1; XP 0; existing modifiers apply. | ../heroes/individual/assassin.png | — |
| reincarnate-guardian | Reincarnate Guardian | Reencarnar Guardião | Reincarnates a Level 1 Guardian to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Guardião para lutar ao lado dos seus heróis. | Tier 2; XP 0; existing modifiers apply. | ../heroes/individual/guardian.png | — |
| reincarnate-barbarian | Reincarnate Barbarian | Reencarnar Bárbaro | Reincarnates a Level 1 Barbarian to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Bárbaro para lutar ao lado dos seus heróis. | Tier 2; XP 0; existing modifiers apply. | ../heroes/individual/barbarian.png | — |
| reincarnate-cleric | Reincarnate Cleric | Reencarnar Clérigo | Reincarnates a Level 1 Cleric to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Clérigo para lutar ao lado dos seus heróis. | Tier 2; XP 0; existing modifiers apply. | ../heroes/individual/cleric.png | — |
| reincarnate-firemage | Reincarnate Firemage | Reencarnar Mago de Fogo | Reincarnates a Level 1 Firemage to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Mago de Fogo para lutar ao lado dos seus heróis. | Tier 2; XP 0; existing modifiers apply. | ../heroes/individual/firemage.png | — |
| reincarnate-bard | Reincarnate Bard | Reencarnar Bardo | Reincarnates a Level 1 Bard to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Bardo para lutar ao lado dos seus heróis. | Tier 2; XP 0; existing modifiers apply. | ../heroes/individual/bard.png | — |
| reincarnate-paladin | Reincarnate Paladin | Reencarnar Paladino | Reincarnates a Level 1 Paladin to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Paladino para lutar ao lado dos seus heróis. | Tier 3; XP 0; existing modifiers apply. | ../heroes/individual/paladin.png | — |
| reincarnate-lancer | Reincarnate Lancer | Reencarnar Lanceiro | Reincarnates a Level 1 Lancer to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Lanceiro para lutar ao lado dos seus heróis. | Tier 3; XP 0; existing modifiers apply. | ../heroes/individual/lancer.png | — |
| reincarnate-druid | Reincarnate Druid | Reencarnar Druida | Reincarnates a Level 1 Druid to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Druida para lutar ao lado dos seus heróis. | Tier 3; XP 0; existing modifiers apply. | ../heroes/individual/druid.png | — |
| reincarnate-necromancer | Reincarnate Necromancer | Reencarnar Necromante | Reincarnates a Level 1 Necromancer to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Necromante para lutar ao lado dos seus heróis. | Tier 3; XP 0; existing modifiers apply. | ../heroes/individual/necromancer.png | — |
| reincarnate-alchemist | Reincarnate Alchemist | Reencarnar Alquimista | Reincarnates a Level 1 Alchemist to fight alongside your heroes. | Reencarna um herói de nível 1 da classe Alquimista para lutar ao lado dos seus heróis. | Tier 3; XP 0; existing modifiers apply. | ../heroes/individual/alchemist.png | — |

## Soul Contract / Contrato de Alma (3)

| Chave | English | Português | Description EN | Descrição PT-BR | Baseline técnica | Arte | Cap |
|---|---|---|---|---|---|---|---|
| common-soul-contract | Common Soul Contract | Contrato de Alma Comum | Reincarnates a random Tier 1 hero at Level 1. | Reencarna um herói aleatório de Tier 1 no nível 1. | Exact tier; free; resolves automatically. | ../visual-assets/png/resources/ashes-souls-gold-contracts.png #3 | — |
| rare-soul-contract | Rare Soul Contract | Contrato de Alma Raro | Reincarnates a random Tier 2 hero at Level 1. | Reencarna um herói aleatório de Tier 2 no nível 1. | Exact tier; free; resolves automatically. | ../visual-assets/png/resources/ashes-souls-gold-contracts.png #4 | — |
| epic-soul-contract | Epic Soul Contract | Contrato de Alma Épico | Reincarnates a random Tier 3 hero at Level 1. | Reencarna um herói aleatório de Tier 3 no nível 1. | Exact tier; free; resolves automatically. | ../visual-assets/png/resources/ashes-souls-gold-contracts.png #5 | — |

## Demonstrações

Sete VFX associados no JSON: `meteor-shower.png` (nome real do arquivo, solicitado como meteor-strike), `thunderstrike.png`, `fire-tornado.png`, `freeze.png`, `black-hole.png`, `summon.png`, `time-distortion.png`. 24 FPS iniciais; recortes definidos em `catalog.json` com base nas grades dos PNGs. Meteor: 8 ativações separadas por 0,75s. Thunderstrike: pontos aleatórios durante 7s (intervalo de preview 1s, parâmetro de gameplay pendente). Fire Tornado: loop em movimento por 5s. Freeze: nos pés da torre e elipse azul com fade. Black Hole: loop com escala crescente e decrescente. Skeleton Army: seis invocações em anel ao redor da torre; os dois pontos superiores são desenhados antes da torre, os outros quatro depois; um esqueleto aparece no frame 8 (base zero) de cada portal e permanece visível até o reinício do preview. O showroom usa a arte do frame 5 do atlas como representação estática da unidade; runtime usa os novos spritesheets animados. Time Distortion: marcha normal antes da ativação, filtro roxo suave por 7s, marcha em câmera lenta, relógio acima da torre quando resta 1s (t=6s), retomada de marcha normal e chegada à torre. A torre idle usa 128×128, 4 colunas, 8 frames, 8 FPS. Demais cartas mantêm previews anteriores. O showroom ilustra efeitos, não simula combate. As artes definitivas de Fire Tornado e Skeleton Army estão nos frames 2 e 5 do atlas atualizado. Não inferir IDs internos a partir de chaves do showroom.

### Skeleton Army — profundidade e unidade compartilhada

A regra visual vale no showroom e no jogo: portal e esqueleto atrás da torre quando seu ponto de chão estiver atrás; os dois pontos superiores do anel devem ficar atrás da torre, os demais quatro na frente. Cada portal cria exatamente uma unidade, total seis. O frame 8 do preview é uma referência visual de aparecimento, não um tempo obrigatório de gameplay. Necromancer e carta usam a mesma unidade aliada, não uma classe de herói. Ver [contrato de animação do summon](../hero-animations.md#summon-necro_skeleton--15122026).

### Previews de controle — ajuste visual (15/12/2026)

Freeze: VFX deslocado 30px para baixo em relação à âncora da torre no canvas; área elíptica azul-clara sem corte, esqueletos inimigos imóveis e tint azul enquanto ativos. Black Hole: centro de preview elevado para y=150, elipse roxa de semieixos 160/80 no canvas e esqueletos convergindo ao centro durante 8s. Time Distortion: 1,25s de marcha normal demonstrativa antes da ativação; 7s de efeito com deslocamento e balanço visual a 6% da velocidade de preview, filtro roxo suave; relógio começa no sexto segundo ativo (1s restante); filtro desaparece ao término e inimigos retomam marcha normal até a torre. Todos usam `../mobs/enemies/skeleton_warrior.png`, frame idle 0 (80×80), com sway/bob procedural apenas quando caminham, conforme Enemy Animation System. Tempos de introdução/chegada, velocidade visual, posição e escala são exclusivos do showroom, não parâmetros de balanceamento. A antecipação de 1s substitui a referência visual anterior de 2s para o relógio; runtime ainda deve ser verificado pelo Codex.

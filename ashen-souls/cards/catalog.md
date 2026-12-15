# Ashen Souls — Card Showroom / Catálogo bilíngue

15/12/2026 · 48 cartas · [Galeria](index.html) · [Dados JSON](catalog.json) · [Regras oficiais](../roguelike-cards.md) · [Atlas](../card-illustrations.md).

Este catálogo registra os textos de apresentação e a baseline de design; não comprova runtime. O HTML lê `catalog.json` diretamente. Em cada revisão, atualizar JSON e esta tabela na mesma alteração, mantendo `roguelike-cards.md` coerente. Chaves de showroom não são necessariamente IDs internos. Descrições são baseline sem modificadores. Passivas acumulam linearmente durante a run e afetam heróis elegíveis presentes/futuros. World Events não pertencem ao catálogo. Time Distortion permanece pendente de aceite.

## Offensive / Ofensiva (7)

| Chave | English | Português | Description EN | Descrição PT-BR | Baseline técnica | Arte | Cap |
|---|---|---|---|---|---|---|---|
| meteor-shower | Meteor Shower | Chuva de Meteoros | Calls down 5 meteors at random locations across the battlefield. | Invoca 5 meteoros em locais aleatórios do campo de batalha. | 5 impacts / 3 s; 5 damage each; radius 100 px; overlapping hits allowed. | images/cards-illustrations.png #0 | — |
| thunderstrike | Thunderstrike | Golpe Trovejante | Strikes the largest group of enemies with a powerful lightning bolt. | Atinge a maior concentração de inimigos com um poderoso raio. | 12 damage; radius 40 px; single impact. | images/cards-illustrations.png #1 | — |
| inferno | Inferno | Inferno | Engulfs the largest group of enemies in flames for 6 seconds. | Envolve a maior concentração de inimigos em chamas durante 6 segundos. | 2 damage every 1 s; 6 s; radius 85 px. | images/cards-illustrations.png #2 | — |
| freeze | Freeze | Congelamento | Freezes enemies around the tower for 5 seconds. Frozen enemies take 20% increased damage. | Congela os inimigos ao redor da torre por 5 segundos. Inimigos congelados recebem 20% a mais de dano. | Radius 200 px; common enemies present on activation; no bosses; movement blocked, attacks unchanged; refresh, no stacking. | images/cards-illustrations.png #3 | — |
| black-hole | Black Hole | Buraco Negro | Creates a black hole that pulls nearby enemies toward its center, damaging them every 0.5 seconds for 8 seconds. | Cria um buraco negro que atrai inimigos próximos para seu centro, causando dano a cada 0,5 segundo durante 8 segundos. | Radius 160 px; 0.75 damage every 0.5 s; 16 pulses; pull 80 px/s; minimum radius 12 px; bosses take damage but are not pulled. | images/cards-illustrations.png #4 | — |
| arrow-rain | Arrow Rain | Chuva de Flechas | Showers the largest group of enemies with arrows for 3 seconds. | Dispara uma chuva de flechas sobre a maior concentração de inimigos durante 3 segundos. | 3 damage every 1 s; 3 s; radius 75 px. | images/cards-illustrations.png #5 | — |
| time-distortion | Time Distortion | Distorção Temporal | Slows all regular enemies to a crawl and halves boss movement speed for 8 seconds. Heroes are unaffected. | Reduz a movimentação de todos os inimigos comuns a uma velocidade muito baixa e diminui pela metade a velocidade de movimento dos chefes durante 8 segundos. Heróis não são afetados. | Global; 8 s; commons 20 px/s; bosses 50%; no damage; pending runtime validation. | images/cards-illustrations.png #30 | — |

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

Apenas Meteor Shower e Thunderstrike possuem VFX cadastrados inicialmente. Meteor: 96×96, 8 colunas, 25 frames, 24 FPS, cinco impactos demonstrativos ao longo de 3 s. Thunderstrike: 96×128, 8 colunas, 16 frames, 24 FPS. Torre: `images/tower_idle.png`, 128×128, 4 colunas, 8 frames, somente em Freeze (origem), Tower Restoration e passivas de torre. Demais demonstrações aguardam assets/decisões; não simulam gameplay. Contagens de frames e FPS são configurações de preview, ajustáveis. Novos VFX: configurar `demo.sprite` (file, cell, columns, frames, fps, scale), `demo.mode` e `demo.tower` no JSON. Não alterar geometria ou balanceamento a partir do preview.

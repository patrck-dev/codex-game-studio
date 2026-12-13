# P02.1 · Fichas, maestrias e medidas

O [baseline JSON](p02-1-baseline-equivalencia.json) conserva referências brutas em `heroes.reference`, quatro raridades, parâmetros de básico e skill, combinações com todas as maestrias, globais isoladas, condições medidas e hashes dos consumidores. Os valores tabelados são do runtime congelado. Coeficientes de dano multiplicam o ATK quando o caminho usa ATK; cura, escudo e invocação seguem as bases indicadas. Decimais abaixo são arredondados para leitura.

## 14 classes

`Legacy` e Common têm o mesmo HP/ATK. Rare acrescenta +1/+1 e Epic +2/+2. Para as quatro variantes, a fixture capturou separadamente os demais campos.

| Classe | Tier, especialização | HP/ATK Common · Rare · Epic | Intervalo básico (s) · MOVE (px/s) · projétil (px/s) | Básico | Skill e cooldown inicial |
| --- | --- | --- | --- | --- | --- |
| knight | 1 · HP +1 | 5/2 · 6/3 · 7/4 | 1,5 · 75 · — | **Sword Strike** · 1×, alcance 40 px | **Sword Slash** · 1,4×, até 3, cone 110°, alcance 52 px · CD 5 s |
| archer | 1 · MOVE +1 | 4/2 · 5/3 · 6/4 | 1,5 · 77 · 320 | **Arrow Shot** · 1× no primário, alcance 160 px | **Precise Shot** · 2× no primário, alcance 160 px · CD 5 s |
| mage | 1 · ATK +1 | 4/3 · 5/4 · 6/5 | 2 · 60 · 240 | **Magic Orb** · 1× no primário, alcance 140 px | **Arcane Bolt** · 1,7× no primário, alcance 140 px · CD 6 s |
| assassin | 1 · FREQ +1 | 4/2 · 5/3 · 6/4 | 1,363636 · 75 · — | **Dagger Strike** · 1×, alcance 40 px | **Twin Strike** · 2 × 1 com 0,12 s entre golpes, alcance 40 px · CD 4 s |
| guardian | 2 · HP +1 | 8/3 · 9/4 · 10/5 | 1,5 · 75 · — | **Heavy Swing** · 0,7×, até 3, cone 80°, alcance 40 px | **Shield Bash** · 1,2×, até 3, cone 100°, alcance 48 px · CD 6 s |
| barbarian | 2 · ATK +1 | 7/4 · 8/5 · 9/6 | 1,5 · 75 · — | **Axe Sweep** · 0,65×, até 3, raio 40 px, alcance 40 px | **Whirlwind** · 1×, até 5, raio 50 px, alcance 50 px · CD 6 s |
| cleric | 2 · ALC +1 | 7/3 · 8/4 · 9/5 | 2 · 60 · 240 | **Holy Bolt** · 1× no primário, alcance 154 px | **Divine Blessing** · cura 15% HP máx. do receptor + ATK 15%, 3 s, raio 120 px · CD 5 s |
| firemage | 2 · ATK +1, ALC +1 | 7/4 · 8/5 · 9/6 | 2 · 60 · 240 | **Ember Shot** · 0,85× no primário + 0,35× em até 2 secundários, raio 32 px, alcance 154 px | **Fireball** · 1× no primário + 0,6× em até 5 secundários, raio 60 px, alcance 154 px · CD 6 s |
| bard | 2 · ALC +1 | 7/3 · 8/4 · 9/5 | 2 · 60 · 240 | **Sound Wave** · 0,65×, até 2, cone 70°, alcance 99 px | **War Anthem** · frequência +25%, 5 s, raio 120 px · CD 8 s |
| paladin | 3 · HP +1 | 10/4 · 11/5 · 12/6 | 1,5 · 75 · — | **Holy Cleave** · 0,85×, até 2, cone 85°, alcance 40 px | **Divine Judgment** · dano 1,5× até 8; escudo 20% HP máx., 4 s, raio 80 px · CD 6 s |
| lancer | 3 · ATK +1, MOVE +1 | 9/5 · 10/6 · 11/7 | 1,5 · 82,5 · — | **Spear Thrust** · 1×, até 2, secundário 0,6×, largura 16 px, alcance 64 px | **Piercing Lance** · 1,25×, até 6, largura 24 px, alcance 100 px · CD 5 s |
| druid | 3 · HP +1, FREQ +1 | 10/4 · 11/5 · 12/6 | 1,818182 · 60 · 240 | **Thorn Burst** · 0,7×, até 3, raio 32 px, alcance 140 px | **Nature’s Grasp** · 0,5× impacto + 0,5×/pulso a cada 1 s por 2 s, cap 8; chefe também recebe pulsos próprios, raio 80 px, alcance 140 px · CD 6 s |
| necromancer | 3 · ATK +1, ALC +1 | 9/5 · 10/6 · 11/7 | 2 · 60 · 240 | **Shadow Bolt** · 1× no primário, alcance 154 px | **Raise the Dead** · até 2 por invocador, HP 40%, ATK 50%, vida 12 s · CD 5 s |
| alchemist | 3 · MOVE +1 | 9/4 · 10/5 · 11/6 | 2 · 66 · 240 | **Volatile Flask** · 0,65× impacto, cap 3, raio 38 px, alcance 140 px | **Corrosive Flask** · 0,75× impacto, cap 8 + 0,35×/pulso a cada 1 s por 5 s, raio 70 px, alcance 140 px · CD 7 s |

A coluna projétil omite classes melee. A propriedade de velocidade pode existir no loadout mesmo quando o básico não a consome. A skill de suporte usa raio real, mesmo que a função genérica de alcance também retorne um valor no JSON. O lance de frasco é para posição fixa. A descrição de alvo primário/secundário da explosão reflete `HeroSkills._impact`. Cone, faixa, raio e alcance são dimensões distintas na composição.

## Torre

| Fixture | HP atual/máx. | ATK | Intervalo, s | Frequência, Hz | Alcance, px | Flecha, px/s |
| --- | --- | --- | --- | --- | --- | --- |
| `reference` | 30/30 | 1 | 2 | 0,5 | 160 | 300 |
| `tower_hp` | 35/35 | 1 | 2 | 0,5 | 160 | 300 |
| `tower_atk` | 30/30 | 2 | 2 | 0,5 | 160 | 300 |
| `tower_atk_spd` | 30/30 | 1 | 1,818182 | 0,55 | 160 | 300 |
| `all` | 35/35 | 2 | 1,818182 | 0,55 | 160 | 300 |

## 33 maestrias globais

Economia, ofertas e chances permanecem no fluxo de compras e sorteio. Drag é parâmetro tático de arena. As três da torre e as cinco dos heróis são candidatas ao resolver por escopo. O inventário abaixo veio do recurso em execução. A aplicação global dos heróis foi capturada isoladamente no Mage Common; cada global de torre foi capturada sozinha e em conjunto.

| ID | Efeito | Valor | Consumidor |
| --- | --- | --- | --- |
| `capacity_1` | `COIN_CAPACITY` | 2 | ShopStock.apply_mastery · moedas máximas e saldo incremental |
| `capacity_2` | `COIN_CAPACITY` | 2 | ShopStock.apply_mastery · moedas máximas e saldo incremental |
| `capacity_3` | `COIN_CAPACITY` | 2 | ShopStock.apply_mastery · moedas máximas e saldo incremental |
| `capacity_4` | `COIN_CAPACITY` | 2 | ShopStock.apply_mastery · moedas máximas e saldo incremental |
| `capacity_5` | `COIN_CAPACITY` | 2 | ShopStock.apply_mastery · moedas máximas e saldo incremental |
| `capacity_6` | `COIN_CAPACITY` | 2 | ShopStock.apply_mastery · moedas máximas e saldo incremental |
| `capacity_7` | `COIN_CAPACITY` | 3 | ShopStock.apply_mastery · moedas máximas e saldo incremental |
| `common_tier_10` | `COMMON_TIER` | 10 | GameSession._tier_bonuses → PackPool/PackDefinition · chance Common |
| `common_tier_5` | `COMMON_TIER` | 5 | GameSession._tier_bonuses → PackPool/PackDefinition · chance Common |
| `drag_1` | `DRAG_TENTHS` | 3 | GameSession._configure_run → ArenaCombat.try_reposition · décimos de segundo |
| `drag_2` | `DRAG_TENTHS` | 3 | GameSession._configure_run → ArenaCombat.try_reposition · décimos de segundo |
| `drag_3` | `DRAG_TENTHS` | 3 | GameSession._configure_run → ArenaCombat.try_reposition · décimos de segundo |
| `drag_4` | `DRAG_TENTHS` | 3 | GameSession._configure_run → ArenaCombat.try_reposition · décimos de segundo |
| `epic_tier_10` | `EPIC_TIER` | 10 | GameSession._tier_bonuses → PackPool/PackDefinition · chance Epic |
| `epic_tier_5` | `EPIC_TIER` | 5 | GameSession._tier_bonuses → PackPool/PackDefinition · chance Epic |
| `heroes_atk` | `HERO_ATK` | 1 | MasteryProgress.effective_hero · ATK |
| `heroes_hp` | `HERO_HP` | 1 | MasteryProgress.effective_hero · HP máximo |
| `heroes_move` | `HERO_MOVE` | 1 | MasteryProgress.effective_hero · MOVE |
| `heroes_projectile_speed` | `HERO_PROJECTILE` | 1 | MasteryProgress.effective_hero · projéteis de classes não melee |
| `heroes_reach` | `HERO_REACH` | 1 | MasteryProgress.effective_hero · alcance de referência do loadout |
| `offer_1` | `RARE_OFFER` | 1 | ShopStock.apply_mastery · slot Rare |
| `offer_2` | `COMMON_OFFER` | 1 | ShopStock.apply_mastery · slot Common |
| `offer_3` | `RARE_OFFER` | 1 | ShopStock.apply_mastery · slot Rare |
| `offer_4` | `EPIC_OFFER` | 1 | ShopStock.apply_mastery · slot Epic |
| `offer_5` | `RARE_OFFER` | 1 | ShopStock.apply_mastery · slot Rare |
| `offer_6` | `COMMON_OFFER` | 1 | ShopStock.apply_mastery · slot Common |
| `offer_7` | `RARE_OFFER` | 1 | ShopStock.apply_mastery · slot Rare |
| `offer_8` | `EPIC_OFFER` | 1 | ShopStock.apply_mastery · slot Epic |
| `rare_tier_10` | `RARE_TIER` | 10 | GameSession._tier_bonuses → PackPool/PackDefinition · chance Rare |
| `rare_tier_5` | `RARE_TIER` | 5 | GameSession._tier_bonuses → PackPool/PackDefinition · chance Rare |
| `tower_atk` | `TOWER_ATK` | 1 | MasteryProgress.apply_tower · ATK |
| `tower_atk_spd` | `TOWER_SPEED_PERCENT` | 10 | MasteryProgress.apply_tower · frequência |
| `tower_hp` | `TOWER_HP` | 5 | MasteryProgress.apply_tower · HP máximo e atual |

## 56 maestrias individuais

As colunas de configuração vêm de `MasteryProgress.apply_individual` com um único ID, Common, fora da ordem somente na fixture. `ADD` soma, `MULTIPLY` multiplica e `SET` substitui. Cada ID é aplicado na ordem do catálogo e combinado com globais já computadas em run, usando ação própria da unidade para mudanças de parâmetros. O JSON conserva pré-requisitos, custos e a combinação global + cadeia completa. O teste funcional é `tests/hero_skills.gd::_measure_mastery`; a medida de cada linha vem do cenário em execução, não do campo configurado. Zero em uma linha geométrica indica que a unidade de prova estava fora da geometria anterior. O alcance de alvo, o dano ou o tempo registrado na fixture não representam DPS de uma run.

| ID | Efeito de design legado | Operação executada e campo antes → depois | Observação em combate |
| --- | --- | --- | --- |
| `hero.knight.iron_constitution` | HP máximo +1 | `LOADOUT.max_hp` ADD 1 · 5 → 6 | 5 → 6 HP atual no spawn |
| `hero.knight.sword_mastery` | Frequência de ataque básico +10% | `LOADOUT.attack_interval` MULTIPLY 0,909091 · 1,5 → 1,363636 | 1,5 → 1,363636 recarga gravada pelo básico, s |
| `hero.knight.wide_slash` | Raio do cone de Sword Slash ×1,15 | `SKILL.reach` MULTIPLY 1,15 · 52 → 59,8 | 0 → 2,8 HP perdido pelo alvo de teste |
| `hero.knight.cleave_mastery` | Sword Slash: limite 3 → 4 alvos | `SKILL.limit` SET 4 · 3 → 4 | 3 → 4 hits na fixture do Lab |
| `hero.archer.eagle_eye` | Alcance de ataque básico e de lançamento da skill ×1,10 | `LOADOUT.attack_reach` MULTIPLY 1,1 · 160 → 176 | 0 → 2 HP perdido pelo alvo de teste |
| `hero.archer.swift_arrows` | Velocidade dos projéteis básico e skill ×1,20 | `LOADOUT.projectile_speed` MULTIPLY 1,2 · 320 → 384 | 3,200018 → 3,839987 trajeto do projétil em 0,01 s, px |
| `hero.archer.rapid_fire` | Frequência de ataque básico +10% | `LOADOUT.attack_interval` MULTIPLY 0,909091 · 1,5 → 1,363636 | 1,5 → 1,363636 recarga gravada pelo básico, s |
| `hero.archer.deadly_precision` | Precise Shot: multiplicador 2,00 → 2,25 | `SKILL.damage` SET 2,25 · 2 → 2,25 | 4 → 4,5 HP perdido pelo alvo de teste |
| `hero.mage.arcane_knowledge` | ATK +10% | `LOADOUT.attack_damage` MULTIPLY 1,1 · 3 → 3,3 | 3 → 3,3 HP perdido pelo alvo de teste |
| `hero.mage.mana_flow` | Velocidade dos projéteis básico e skill ×1,15 | `LOADOUT.projectile_speed` MULTIPLY 1,15 · 240 → 276 | 2,400014 → 2,760023 trajeto do projétil em 0,01 s, px |
| `hero.mage.lingering_magic` · E10 | Arcane Bolt: alcance de lançamento ×1,10 | `SKILL.reach_multiplier` SET 1,1 · 1 → 1,1 | 0 → 5,1 HP perdido pelo alvo de teste |
| `hero.mage.arcane_empowerment` · E10 | Arcane Bolt: multiplicador 1,70 → 1,90 | `SKILL.damage` SET 1,9 · 1,7 → 1,9 | 5,1 → 5,7 HP perdido pelo alvo de teste |
| `hero.assassin.shadow_step` | MOVE SPD +12% | `LOADOUT.move_speed` MULTIPLY 1,12 · 75 → 84 | 3,75 → 4,200012 trajeto em 0,05 s, px |
| `hero.assassin.quick_hands` | Frequência de ataque básico +10% | `LOADOUT.attack_interval` MULTIPLY 0,909091 · 1,363636 → 1,239669 | 1,363636 → 1,239669 recarga gravada pelo básico, s |
| `hero.assassin.sharpened_daggers` | Twin Strike: cada hit 1,00 → 1,15 × ATK | `SKILL.damage` SET 1,15 · 1 → 1,15 | 4 → 4,6 HP perdido pelo alvo de teste |
| `hero.assassin.relentless_assassin` | Skill CDR +5 p.p.; 4 → 3,8 s sem outros CDR | `LOADOUT.mastery_cdr` ADD 0,05 · 0 → 0,05 | 4 → 3,8 recarga da skill, s |
| `hero.guardian.heavy_armor` | HP máximo +2 | `LOADOUT.max_hp` ADD 2 · 8 → 10 | 8 → 10 HP atual no spawn |
| `hero.guardian.heavy_impact` | Heavy Swing: 0,70 → 0,80 × ATK/alvo | `BASIC.damage` SET 0,8 · 0,7 → 0,8 | 2,1 → 2,4 HP perdido pelo alvo de teste |
| `hero.guardian.shield_expansion` | Raio de Shield Bash: 1,2 M → 1,4 M | `SKILL.reach` SET 56 · 48 → 56 | 0 → 3,6 HP perdido pelo alvo de teste |
| `hero.guardian.reinforced_shield` · E10 | Shield Bash: 1,20 → 1,40 × ATK/alvo | `SKILL.damage` SET 1,4 · 1,2 → 1,4 | 3,6 → 4,2 HP perdido pelo alvo de teste |
| `hero.barbarian.brute_strength` | ATK +10% | `LOADOUT.attack_damage` MULTIPLY 1,1 · 4 → 4,4 | 2,6 → 2,86 HP perdido pelo alvo de teste |
| `hero.barbarian.blood_rush` | MOVE SPD +10% | `LOADOUT.move_speed` MULTIPLY 1,1 · 75 → 82,5 | 3,75 → 4,125 trajeto em 0,05 s, px |
| `hero.barbarian.expanded_whirlwind` | Raio de Whirlwind: 1,25 M → 1,5 M | `SKILL.radius` SET 60 · 50 → 60 | 0 → 4 HP perdido pelo alvo de teste |
| `hero.barbarian.furious_cleave` | Whirlwind: limite 5 → 6 alvos | `SKILL.limit` SET 6 · 5 → 6 | 5 → 6 hits na fixture do Lab |
| `hero.cleric.sacred_protection` | HP máximo +1 | `LOADOUT.max_hp` ADD 1 · 7 → 8 | 7 → 8 HP atual no spawn |
| `hero.cleric.greater_blessing` | Cura: 15% → 18% do HP máximo do receptor | `SKILL.magnitude` SET 0,18 · 0,15 → 0,18 | 0,75 → 0,9 HP curado do aliado |
| `hero.cleric.divine_reach` | Raio de Divine Blessing: 3 M → 3,6 M | `SKILL.radius` SET 144 · 120 → 144 | 0 → 0,75 HP curado do aliado |
| `hero.cleric.holy_empowerment` | Buff ATK: +15% → +18% | `SKILL.blessing_power` SET 0,18 · 0,15 → 0,18 | 2,3 → 2,36 ATK do aliado |
| `hero.firemage.flame_mastery` | ATK +10% | `LOADOUT.attack_damage` MULTIPLY 1,1 · 4 → 4,4 | 3,4 → 3,74 HP perdido pelo alvo de teste |
| `hero.firemage.burning_embers` | Ember Shot: dano secundário 0,35 → 0,45 × ATK | `BASIC.secondary` SET 0,45 · 0,35 → 0,45 | 1,4 → 1,8 HP perdido pelo alvo de teste |
| `hero.firemage.greater_explosion` | Raio de Fireball: 1,5 M → 1,8 M | `SKILL.radius` SET 72 · 60 → 72 | 0 → 2,4 HP perdido pelo alvo de teste |
| `hero.firemage.infernal_blast` | Fireball: dano secundário 0,60 → 0,70 × ATK | `SKILL.secondary` SET 0,7 · 0,6 → 0,7 | 2,4 → 2,8 HP perdido pelo alvo de teste |
| `hero.bard.resonance` | Sound Wave: limite 2 → 3 alvos | `BASIC.limit` SET 3 · 2 → 3 | 2 → 3 hits na fixture do Lab |
| `hero.bard.echoing_anthem` | Raio de War Anthem: 3 M → 3,45 M | `SKILL.radius` SET 138 · 120 → 138 | 1 → 1,25 multiplicador de frequência do aliado |
| `hero.bard.lasting_melody` | Duração do buff: 5 → 5,5 s | `SKILL.duration` SET 5,5 · 5 → 5,5 | 4,416667 → 4,916667 duração restante após janela da fixture, s |
| `hero.bard.song_of_war` | Buff de frequência básica: +25% → +30% | `SKILL.magnitude` SET 0,3 · 0,25 → 0,3 | 1,25 → 1,3 multiplicador de frequência do aliado |
| `hero.paladin.divine_armor` | HP máximo +2 | `LOADOUT.max_hp` ADD 2 · 10 → 12 | 10 → 12 HP atual no spawn |
| `hero.paladin.sacred_blade` | Holy Cleave: 0,85 → 0,95 × ATK/alvo | `BASIC.damage` SET 0,95 · 0,85 → 0,95 | 3,4 → 3,8 HP perdido pelo alvo de teste |
| `hero.paladin.radiant_judgment` | Raio de Divine Judgment: 2 M → 2,3 M | `SKILL.radius` SET 92 · 80 → 92 | 0 → 6 HP perdido pelo alvo de teste |
| `hero.paladin.divine_aegis` | Escudo: 20% → 25% do HP máximo do receptor | `SKILL.magnitude` SET 0,25 · 0,2 → 0,25 | 1 → 1,25 escudo aplicado ao aliado |
| `hero.lancer.swift_advance` | MOVE SPD +10% | `LOADOUT.move_speed` MULTIPLY 1,1 · 82,5 → 90,75 | 4,125 → 4,537476 trajeto em 0,05 s, px |
| `hero.lancer.piercing_spear` | Spear Thrust: segundo alvo 0,60 → 0,75 × ATK | `BASIC.secondary` SET 0,75 · 0,6 → 0,75 | 3 → 3,75 HP perdido pelo alvo de teste |
| `hero.lancer.wide_thrust` | Largura total de Piercing Lance: 0,6 M → 0,75 M | `SKILL.width` SET 30 · 24 → 30 | 0 → 6,25 HP perdido pelo alvo de teste |
| `hero.lancer.lance_mastery` | Piercing Lance: 1,25 → 1,40 × ATK/alvo | `SKILL.damage` SET 1,4 · 1,25 → 1,4 | 6,25 → 7 HP perdido pelo alvo de teste |
| `hero.druid.natural_vitality` | HP máximo +2 | `LOADOUT.max_hp` ADD 2 · 10 → 12 | 10 → 12 HP atual no spawn |
| `hero.druid.thorn_expansion` | Raio de Thorn Burst ×1,15 | `BASIC.radius` MULTIPLY 1,15 · 32 → 36,8 | 0 → 2,8 HP perdido pelo alvo de teste |
| `hero.druid.grasp_of_nature` · E10 | Raio de Nature's Grasp: 2 M → 2,3 M | `SKILL.radius` SET 92 · 80 → 92 | 0 → 2 HP perdido pelo alvo de teste |
| `hero.druid.ancient_roots` · E10 | Nature's Grasp: cada tick 0,50 → 0,60 × ATK | `SKILL.secondary` SET 0,6 · 0,5 → 0,6 | 6 → 6,8 HP perdido pelo alvo de teste |
| `hero.necromancer.shadow_power` | Shadow Bolt: 1,00 → 1,15 × ATK | `BASIC.damage` SET 1,15 · 1 → 1,15 | 5 → 5,75 HP perdido pelo alvo de teste |
| `hero.necromancer.dark_reach` | Alcance do ataque básico ×1,10 | `LOADOUT.attack_reach` MULTIPLY 1,1 · 154 → 169,4 | 0 → 5 HP perdido pelo alvo de teste |
| `hero.necromancer.reinforced_bones` | HP do esqueleto: 40% → 50% do HP máximo do invocador | `SKILL.magnitude` SET 0,5 · 0,4 → 0,5 | 3,6 → 4,5 HP máximo da invocação |
| `hero.necromancer.undead_mastery` | ATK do esqueleto: 50% → 60% do ATK do invocador | `SKILL.damage` SET 0,6 · 0,5 → 0,6 | 2,5 → 3 ATK da invocação |
| `hero.alchemist.light_equipment` | MOVE SPD +10% | `LOADOUT.move_speed` MULTIPLY 1,1 · 66 → 72,6 | 3,299988 → 3,630005 trajeto em 0,05 s, px |
| `hero.alchemist.volatile_mixture` | Raio de Volatile Flask ×1,15 | `BASIC.radius` MULTIPLY 1,15 · 38 → 43,7 | 0 → 2,6 HP perdido pelo alvo de teste |
| `hero.alchemist.concentrated_acid` · E10 | Corrosive Flask: tick de 0,35 → 0,40 × ATK/s | `SKILL.secondary` SET 0,4 · 0,35 → 0,4 | 4,4 → 4,6 HP perdido pelo alvo de teste |
| `hero.alchemist.advanced_corrosion` · E10 | Corrosive Flask: duração 5 → 6 s | `SKILL.duration` SET 6 · 5 → 6 | 10 → 11,4 HP perdido pelo alvo de teste |

A comparação com Hero Soul Mastery 1.0 confirma os IDs e preserva o sentido dos 56 efeitos. O desdobramento em compras Hero Souls e despertar é futuro. As diferenças de redação entre os catálogos estão listadas abaixo para orientar a comparação. Uma alteração textual não implica mudança de efeito.

| ID com redação distinta | Descrição em Hero Soul Mastery 1.0 |
| --- | --- |


### Sete revisões E10

A comparação do recurso atual com a referência anterior em `1816ceb` identifica Arcane Reach (antigo Lingering Magic, de duração de lentidão para alcance), Arcane Empowerment (coeficiente final 1,90), Reinforced Shield (de empurrão para coeficiente 1,40), Grasp of Nature (raio da área), Ancient Roots e Concentrated Acid (coeficientes por pulso) e Advanced Corrosion (de vulnerabilidade para duração). Em Grasp of Nature, Ancient Roots e Concentrated Acid, o valor gravado pode coincidir com a referência anterior. O consumidor e a semântica passaram a ser da área E11. O chefe conserva sua exceção aprovada de Nature’s Grasp.

[Catálogo legado E10](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-masteries.md) · [Hero Soul Mastery 1.0](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-soul-mastery.md)

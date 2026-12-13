# Ashen Souls — Hero Soul Mastery 1.0

**12/12/2026 — 70 melhorias (56 preservadas + 14 novas), custos e dependências aprovados.** Baseline de playtest, implementação/migração pendentes. [Master GDD 0.27](index.html) · [Hero Progression](hero-progression.md) · [Global Mastery](mastery-tree.md) · [UI](sanctuary-ux-ui.md). As primeiras quatro de cada classe preservam IDs propostos e efeitos da especificação [legada E10](hero-masteries.md); verificar IDs reais no runtime. Sem reintroduzir status negativos.

## Regras
Melhorias exclusivamente em Heroes, moeda Hero Souls universal. Cada classe desperta ao atingir nível 5 pela primeira vez; depois, cinco etapas I → II → III → IV → V. Sem gates entre classes/tiers, sem depender da loja ou de outras melhorias globais. Compra única, permanente, efeito desde reencarnação, inclusive duplicatas. Migração preserva efeitos comprados antes do despertar, sem reembolso/cobrança duplicada; novas aquisições exigem despertar real. Não conceder despertar retroativo por maestria antiga. Custos antigos em PM são históricos. Se aquisição antiga fora de ordem, auditar e preservar progresso sem conceder compras gratuitas ou exigir pagar novamente pela mesma melhoria.

| Etapa | T1 | T2 | T3 |
|---|---:|---:|---:|
| 1 | 2 | 3 | 4 |
| 2 | 3 | 5 | 6 |
| 3 | 5 | 7 | 9 |
| 4 | 7 | 10 | 13 |
| 5 | 10 | 14 | 18 |
| Total por classe | 27 | 39 | 50 |

4 classes T1 = 108; 5 T2 = 195; 5 T3 = 250. Total 553 Hero Souls. 35 Hero Souls nos quatro chefes intermediários por jornada que os derrota, mais eventos; calibrar renda real e custos em conjunto.

## Catálogo completo
M = alcance melee de referência, conforme contrato legado. Valores e coeficientes preservados, efeitos V adicionais a implementar.

### T1 · Knight
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.knight.iron_constitution` | Iron Constitution | 2 | HP máximo +1 |
| 2 · `hero.knight.sword_mastery` | Sword Mastery | 3 | Frequência de ataque básico +10% |
| 3 · `hero.knight.wide_slash` | Wide Slash | 5 | Raio do cone de Sword Slash ×1,15 |
| 4 · `hero.knight.cleave_mastery` | Cleave Mastery | 7 | Sword Slash: limite 3 → 4 alvos |
| 5 · `hero.knight.iron_resolve` | Iron Resolve | 10 | 5% de redução de dano recebido. |

### T1 · Archer
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.archer.eagle_eye` | Eagle Eye | 2 | Alcance de ataque básico e de lançamento da skill ×1,10 |
| 2 · `hero.archer.swift_arrows` | Swift Arrows | 3 | Velocidade dos projéteis básico e skill ×1,20 |
| 3 · `hero.archer.rapid_fire` | Rapid Fire | 5 | Frequência de ataque básico +10% |
| 4 · `hero.archer.deadly_precision` | Deadly Precision | 7 | Precise Shot: multiplicador 2,00 → 2,25 |
| 5 · `hero.archer.master_marksman` | Master Marksman | 10 | +10% dano do ataque básico. |

### T1 · Mage
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.mage.arcane_knowledge` | Arcane Knowledge | 2 | ATK +10% |
| 2 · `hero.mage.mana_flow` | Mana Flow | 3 | Velocidade dos projéteis básico e skill ×1,15 |
| 3 · `hero.mage.lingering_magic` | Arcane Reach | 5 | Arcane Bolt: alcance de lançamento ×1,10 |
| 4 · `hero.mage.arcane_empowerment` | Arcane Empowerment | 7 | Arcane Bolt: multiplicador 1,70 → 1,90 |
| 5 · `hero.mage.arcane_ascension` | Arcane Ascension | 10 | +5 p.p. Skill CDR. |

### T1 · Assassin
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.assassin.shadow_step` | Shadow Step | 2 | MOVE SPD +12% |
| 2 · `hero.assassin.quick_hands` | Quick Hands | 3 | Frequência de ataque básico +10% |
| 3 · `hero.assassin.sharpened_daggers` | Sharpened Daggers | 5 | Twin Strike: cada hit 1,00 → 1,15 × ATK |
| 4 · `hero.assassin.relentless_assassin` | Relentless Assassin | 7 | Skill CDR +5 p.p.; 4 → 3,8 s sem outros CDR |
| 5 · `hero.assassin.lethal_blades` | Lethal Blades | 10 | +10% dano do ataque básico. |

### T2 · Guardian
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.guardian.heavy_armor` | Heavy Armor | 3 | HP máximo +2 |
| 2 · `hero.guardian.heavy_impact` | Heavy Impact | 5 | Heavy Swing: 0,70 → 0,80 × ATK/alvo |
| 3 · `hero.guardian.shield_expansion` | Shield Expansion | 7 | Raio de Shield Bash: 1,2 M → 1,4 M |
| 4 · `hero.guardian.reinforced_shield` | Reinforced Shield | 10 | Shield Bash: 1,20 → 1,40 × ATK/alvo |
| 5 · `hero.guardian.unbreakable_guard` | Unbreakable Guard | 14 | 8% de redução de dano recebido. |

### T2 · Barbarian
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.barbarian.brute_strength` | Brute Strength | 3 | ATK +10% |
| 2 · `hero.barbarian.blood_rush` | Blood Rush | 5 | MOVE SPD +10% |
| 3 · `hero.barbarian.expanded_whirlwind` | Expanded Whirlwind | 7 | Raio de Whirlwind: 1,25 M → 1,5 M |
| 4 · `hero.barbarian.furious_cleave` | Furious Cleave | 10 | Whirlwind: limite 5 → 6 alvos |
| 5 · `hero.barbarian.relentless_fury` | Relentless Fury | 14 | +10% frequência de ataque básico. |

### T2 · Cleric
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.cleric.sacred_protection` | Sacred Protection | 3 | HP máximo +1 |
| 2 · `hero.cleric.greater_blessing` | Greater Blessing | 5 | Cura: 15% → 18% do HP máximo do receptor |
| 3 · `hero.cleric.divine_reach` | Divine Reach | 7 | Raio de Divine Blessing: 3 M → 3,6 M |
| 4 · `hero.cleric.holy_empowerment` | Holy Empowerment | 10 | Buff ATK: +15% → +18% |
| 5 · `hero.cleric.divine_devotion` | Divine Devotion | 14 | +5 p.p. Skill CDR. |

### T2 · Firemage
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.firemage.flame_mastery` | Flame Mastery | 3 | ATK +10% |
| 2 · `hero.firemage.burning_embers` | Burning Embers | 5 | Ember Shot: dano secundário 0,35 → 0,45 × ATK |
| 3 · `hero.firemage.greater_explosion` | Greater Explosion | 7 | Raio de Fireball: 1,5 M → 1,8 M |
| 4 · `hero.firemage.infernal_blast` | Infernal Blast | 10 | Fireball: dano secundário 0,60 → 0,70 × ATK |
| 5 · `hero.firemage.fire_lord` | Fire Lord | 14 | +10% dano de Fireball, uma vez por hit. |

### T2 · Bard
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.bard.resonance` | Resonance | 3 | Sound Wave: limite 2 → 3 alvos |
| 2 · `hero.bard.echoing_anthem` | Echoing Anthem | 5 | Raio de War Anthem: 3 M → 3,45 M |
| 3 · `hero.bard.lasting_melody` | Lasting Melody | 7 | Duração do buff: 5 → 5,5 s |
| 4 · `hero.bard.song_of_war` | Song of War | 10 | Buff de frequência básica: +25% → +30% |
| 5 · `hero.bard.eternal_symphony` | Eternal Symphony | 14 | +5 p.p. Skill CDR. |

### T3 · Paladin
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.paladin.divine_armor` | Divine Armor | 4 | HP máximo +2 |
| 2 · `hero.paladin.sacred_blade` | Sacred Blade | 6 | Holy Cleave: 0,85 → 0,95 × ATK/alvo |
| 3 · `hero.paladin.radiant_judgment` | Radiant Judgment | 9 | Raio de Divine Judgment: 2 M → 2,3 M |
| 4 · `hero.paladin.divine_aegis` | Divine Aegis | 13 | Escudo: 20% → 25% do HP máximo do receptor |
| 5 · `hero.paladin.sacred_resolve` | Sacred Resolve | 18 | 8% de redução de dano recebido. |

### T3 · Lancer
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.lancer.swift_advance` | Swift Advance | 4 | MOVE SPD +10% |
| 2 · `hero.lancer.piercing_spear` | Piercing Spear | 6 | Spear Thrust: segundo alvo 0,60 → 0,75 × ATK |
| 3 · `hero.lancer.wide_thrust` | Wide Thrust | 9 | Largura total de Piercing Lance: 0,6 M → 0,75 M |
| 4 · `hero.lancer.lance_mastery` | Lance Mastery | 13 | Piercing Lance: 1,25 → 1,40 × ATK/alvo |
| 5 · `hero.lancer.spear_supremacy` | Spear Supremacy | 18 | +10% alcance de ataque básico. |

### T3 · Druid
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.druid.natural_vitality` | Natural Vitality | 4 | HP máximo +2 |
| 2 · `hero.druid.thorn_expansion` | Thorn Expansion | 6 | Raio de Thorn Burst ×1,15 |
| 3 · `hero.druid.grasp_of_nature` | Grasp of Nature | 9 | Raio de Nature's Grasp: 2 M → 2,3 M |
| 4 · `hero.druid.ancient_roots` | Ancient Roots | 13 | Nature's Grasp: cada tick 0,50 → 0,60 × ATK |
| 5 · `hero.druid.ancient_grove` | Ancient Grove | 18 | Nature's Grasp: +1 s de duração e um pulso adicional. |

### T3 · Necromancer
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.necromancer.shadow_power` | Shadow Power | 4 | Shadow Bolt: 1,00 → 1,15 × ATK |
| 2 · `hero.necromancer.dark_reach` | Dark Reach | 6 | Alcance do ataque básico ×1,10 |
| 3 · `hero.necromancer.reinforced_bones` | Reinforced Bones | 9 | HP do esqueleto: 40% → 50% do HP máximo do invocador |
| 4 · `hero.necromancer.undead_mastery` | Undead Mastery | 13 | ATK do esqueleto: 50% → 60% do ATK do invocador |
| 5 · `hero.necromancer.restless_dead` | Restless Dead | 18 | +10% frequência de ataque dos esqueletos invocados. |

### T3 · Alchemist
| Ordem / ID | Melhoria | Hero Souls | Efeito |
|---|---|---:|---|
| 1 · `hero.alchemist.light_equipment` | Light Equipment | 4 | MOVE SPD +10% |
| 2 · `hero.alchemist.volatile_mixture` | Volatile Mixture | 6 | Raio de Volatile Flask ×1,15 |
| 3 · `hero.alchemist.concentrated_acid` | Concentrated Acid | 9 | Corrosive Flask: tick de 0,35 → 0,40 × ATK/s |
| 4 · `hero.alchemist.advanced_corrosion` | Advanced Corrosion | 13 | Corrosive Flask: duração 5 → 6 s |
| 5 · `hero.alchemist.perfect_formula` | Perfect Formula | 18 | Corrosive Flask: +2 alvos por pulso. |

## Integração e validação
Usar resolver de [Mastery Tree 3.0](mastery-tree.md), sem repetir bônus globais no efeito individual. CDR apenas skill, respeitar cap individual legado e teto combinado. Nature's Grasp mantém impacto inicial e acrescenta um tick ao perfil E10, sem root. Perfect Formula amplia cap de pulso de Corrosive Flask de 8 para 10 se confirmado no catálogo/runtime E11; não alterar impacto inicial nem basic. Restless Dead modifica intervalo de ataques da invocação, não quantidade, vida útil ou cooldown de Necromancer. Fire Lord aplica multiplicador específico uma vez, sem reintroduzir queimadura. Verificar as 56 melhorias existentes com seus testes focais legados; validar cada uma das 14 novas isoladamente, cadeia, moeda, despertar, saves, duplicatas e Hero Lab sem progresso. UI mostra progresso 0/5, próxima etapa, custo/efeito, estados adquirida/disponível/bloqueada e confirmação explícita. Nenhuma raridade individual. Não confundir Tier de classe (T1/T2/T3) com etapa de melhoria (I–V).


## Referência de produção visual
[Permanent Progression — Visual Assets 1.0](permanent-progression-visual-assets.md): inventário dos assets recebidos e orientações de reutilização. Produção gráfica concluída; integração pendente. Não altera as regras deste documento.


## P09.3 — Autorização de implementação (13/12/2026)

O desenvolvedor aprovou P09.2, a preservação dos resultados matemáticos legados e a composição aditiva de novas fontes elegíveis. P09.3 autorizada exclusivamente no playtest isolado. Implementar as 70 compras do catálogo (553 Hero Souls, sendo 200 para as 14 etapas V); preservar os 56 IDs/efeitos e aquisições legadas conforme mapa P09.1. Reutilizar compras atômicas, terminal P08.4 e resolver P09.2. Novas compras exigem despertar permanente confirmado e pré-requisitos da cadeia; preservar aquisições fora de ordem sem completar lacunas gratuitamente nem exigir nova cobrança. Apenas em Heroes/Santuário, sem gates de tier ou classe; aplicar a todos os recrutas da classe, incluindo duplicatas, conforme catálogo. Validação dos 14 novos efeitos e regressões focadas das 56 existentes, sem modificar escopos legados ou introduzir status negativos. Interface funcional EN/PT-BR, layout definitivo P09.4. Se divergência material de efeito/cap, reportar antes de mudar regra. Nenhum save real, migração, restituição ou conversão efetiva autorizados. Critérios completos no [Plano Operacional](operational-development-plan.md).


## P09.3 — Validação técnica (13/12/2026)

Conforme resumo de entrega do Codex, implementadas 70 melhorias individuais no playtest isolado (553 Hero Souls no catálogo completo), com 14 efeitos novos validados e 56 efeitos equivalentes ao baseline. Novas compras exigem despertar e etapas anteriores; aquisições legadas preservadas mesmo em classes adormecidas ou com lacunas na cadeia. Compras únicas, saldo insuficiente, rollback por falha de gravação, recarga e paridade jornada/Hero Lab/novos recrutas relatados como aprovados; confirmação de compra EN/PT-BR validada. Playtest: tools/playtest_p04.gd -- --hero-mastery-fixture --locale=pt_BR, perfil descartável, Heróis. Aguarda aceite explícito da P09.3. Interface definitiva e ensaio integrado de migração reservados à P09.4. Nenhuma migração real autorizada.


## P09.3 — Aceite definitivo (13/12/2026)

Aprovada expressamente pelo desenvolvedor conforme resumo de validação. P09.4 autorizada para interface final, topologia global e ensaio integrado em ambiente descartável, preservando os 70 efeitos, regras de compra, despertar e matemática legada. Nenhuma migração real autorizada; não alterar os direitos adquiridos.

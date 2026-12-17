# Ashen Souls — Soul Bar, Roguelike Cards & Active Spells 1.3

**15/12/2026 — Catálogo de design de 48 cartas (47 anteriores + Time Distortion); World Events permanecem fora das cartas.** Time Distortion implementada em caráter experimental, com aceite pendente. Ativação automática e substituições Freeze/Black Hole incorporadas à especificação de design; implementação e parâmetros exatos dependem dos relatórios do Codex. [Card Showroom](cards/index.html) · [Catálogo bilíngue](cards/catalog.md). [Master GDD 0.27](index.html) · [Ashes](ashes-system.md) · [Soul Contracts](soul-contracts.md) · [Hero Progression](hero-progression.md) · [Persistent Damage Area](damage-area-system.md).

## Soul Bar
Barra de Almas no topo do HUD, com preenchimento progressivo sem números: não exibir Ashes atuais na barra, capacidade, limiar, quantidade faltante ou contagem numérica de nível da barra. O saldo de recursos pode aparecer separadamente. A cada limiar, pausar simulação e oferecer exatamente três cartas do mesmo grupo de sorteio, preferencialmente distintas (contratos podem repetir como fallback); escolher exatamente uma, sem custo, sem limite de tempo e sem reroll inicialmente.
- Cada inimigo comum concede 1 Ashes. Cada Ashes alimenta igualmente a recompensa permanente e o progresso temporário da barra, sem gasto permanente ao escolher carta.
- P14.3 aprovada em 14/12/2026: capacidade inicial de 10 Ashes e incremento de +5 Ashes por escolha concluída (substitui +10). Ambos configuráveis e não visíveis na UI. Para escolha n, limiar individual sem modificadores = 10 + (n−1) × 5; sequência 10, 15, 20, 25...; total cumulativo = 10n + 5n(n−1)/2. Preservar modificadores e arredondamento vigentes.
- Excedente preservado; múltiplos limiares processados sequencialmente enquanto a simulação permanece pausada. Não desperdiçar Ashes nem debitar novamente ao resolver cartas. A capacidade cresce uma vez por escolha, não por carta oferecida.
- Meta anterior de 15–25 escolhas por jornada completa permanece referência provisória de pacing, não obrigação de spawn ou limite. Aferir em jogo com recompensas de 1 Ashes e ajustar curva/densidade das hordas em conjunto; não inflar atributos ou introduzir hordas durante chefes para atingir a meta.
- Ashes do baú intermediário (10 no baseline) alimentam a barra; confirmar recompensa pausada primeiro, resolver escolhas acumuladas antes da transição. Reconciliação final apenas para recompensa permanente; não abrir cartas após vitória ou derrota.
- Preenchimento suave, brilho de coleta, feedback de proximidade do limiar e efeito visual/sonoro de conclusão; sem contagem numérica na Soul Bar. Ver [Ashes System 1.2](ashes-system.md) e [Boss System](boss-system.md).

## 1. Catálogo inicial e pesos de categoria
| Categoria | Quantidade | Peso-base |
|---|---:|---:|
| Active Offensive | 7 | 25 |
| Active Support | 6 | 15 |
| Passive Hero | 12 | 20 |
| Passive Tower | 6 | 10 |
| Hero Recruitment | 14 | 15 |
| Soul Contract | 3 | 15 |
| Total | 48 | 100 |

Sem raridade própria das cartas. Tier continua sendo propriedade fixa da classe/contrato. São 31 cartas de efeitos ativos/passivos e 17 de recrutamento/contrato. Os seis pesos-base acima refletem o Resource de balanceamento já existente no runtime (HAR-04), sem rebalanceamento nesta entrega. São relativos e normalizados somente entre categorias elegíveis do grupo selecionado. IDs estáveis, dados e textos localizáveis.

As áreas de chão usam o raio como semieixo horizontal. O semieixo vertical usa 50% desse valor por padrão. Seleção automática, aplicação e representação visual usam a mesma geometria.

## 2. Active Offensive (7)
| Carta | PT-BR | Efeito | Raio |
|---|---|---|---|
| Meteor Shower | Chuva de Meteoros | 8 impactos próximos à torre (primeiro na maior concentração; demais aleatórios), intervalo 0,75s; preservar dano por impacto e sobreposição | 100 px/impacto (baseline anterior) |
| Thunderstrike | Golpe Trovejante | Raios próximos à torre por 7s (primeiro na maior concentração; demais aleatórios); preservar dano, intervalo e raio atuais | 40 px (baseline anterior) |
| Fire Tornado | Tornado de Fogo | Surge no inimigo mais próximo da torre; persegue inimigos próximos; 3 de dano a cada 0,4s por 5s | A confirmar (proposta 60 px) |
| Freeze | Congelamento | Imobiliza comuns presentes na ativação por 5s; impede ataques; +20% dano recebido; sem dano direto | Raio atual × 1,15 (refinamento adicional) |
| Black Hole | Buraco Negro | Atrai comuns ao centro por 6s; dano a cada 0,5s (12 pulsos base); chefes recebem dano, sem atração; centro em anel próximo à torre | 160 px (baseline anterior, preservar raio efetivo atual) |
| Skeleton Army | Exército de Esqueletos | Invoca 6 esqueletos idênticos aos do Necromancer em posições válidas distribuídas em anel ao redor da torre | Anel de spawn |
| Time Distortion | Distorção Temporal | Controle global por 6s; ver especificação abaixo | Arena inteira |

Dano fixo de carta, sem multiplicação automática pelo ATK de heróis, sem fogo amigo. Todas as cartas têm ativação automática. Black Hole escolhe a maior concentração de inimigos entre centros válidos no anel elíptico de ativação (semieixos horizontais mínimo 180 px e máximo 320 px, baseline configurável); fallback aleatório restrito à mesma região. Meteor Shower e Thunderstrike escolhem o primeiro impacto na maior concentração atingível por um centro válido e os demais aleatoriamente na elipse centrada na torre (semieixo horizontal máximo 250 px, sem exclusão central); ver refinamento de 17/12/2026. A região de ativação é independente da área de efeito. Fire Tornado é uma área móvel; demais áreas persistentes permanecem fixas; pulsos após o primeiro intervalo de tempo ativo até a duração, sem pulso em t=0, reavaliando os alvos. Reutilizar resolver e Persistent Damage Area; áreas distintas aplicam hits independentes. Black Hole: reduzir a velocidade de atração atual (proposta −30%, valor final a confirmar), raio mínimo 12 px, comuns que entram posteriormente também afetados; colisões preservadas, áreas sobrepostas priorizam centro mais próximo sem somar forças. Freeze: consulta única na ativação; comuns presentes ficam imóveis e azul-claros, recebem ×1,20 dano, não iniciam nem concluem ataques e não causam hits de ataques interrompidos enquanto congelados; novos entrantes não são afetados, chefes imunes; reaplicação renova, não acumula. Freeze tem prioridade sobre atração; Time Distortion mantém sua regra global atual (locomoção reduzida, bloqueio de novos ataques e suspensão de skills de chefes já iniciadas); Freeze e Black Hole mantêm suas prioridades. Essas são exceções explícitas de controle, sem framework genérico de status; não reintroduzir demais sistemas descartados. Parâmetros são baselines de design configuráveis; o desenvolvedor relatou bom desempenho de Freeze/Black Hole, sem benchmark independente nesta revisão. Skeleton Army é exceção autorizada de invocação por carta: reutilizar exatamente as unidades e lógica do Necromancer; preservar regras de duração, atributos, IA e limpeza, validar capacidade. Não é recrutamento de herói.

## 3. Active Support (6)
| Carta | PT-BR | Efeito | Raio/alvo |
|---|---|---|---|
| Divine Healing | Cura Divina | Cura 10% do HP máximo por segundo por 10 s, todos os heróis vivos na ativação | Global |
| Sacred Ground | Solo Sagrado | Cura integral instantânea na maior concentração de heróis feridos | 100 px |
| Battle Fury | Fúria de Batalha | +30% ATK e +20% frequência de ataque básico por 10 s a todos os heróis vivos | Global |
| Guardian's Blessing | Bênção do Guardião | Redução de 40% do dano recebido por 8 s em todos os heróis vivos | Global |
| Tower Restoration | Restauração da Torre | Cura instantânea de 30% do HP máximo da torre; automática, sem mira | Torre |
| Arcane Renewal | Renovação Arcana | Completa imediatamente a carga da skill especial de todos os heróis vivos; ativação respeita condições normais | Global |

Todas ativam automaticamente. Efeitos globais de heróis abrangem os vivos na ativação; Sacred Ground escolhe a maior concentração de feridos (empate por déficit proporcional total de HP, fallback para concentração de vivos), sem área persistente. Cura limitada ao HP máximo, sem ressurreição. Buffs idênticos não somam; renovar duração. Guardian's Blessing concede 40 pontos percentuais de redução, respeitando o cap interno do resolver. Battle Fury modifica frequência básica, não Skill CDR. Arcane Renewal completa a carga sem alterar cooldown base ou violar requisitos de execução. Buffs e efeitos periódicos contam somente tempo ativo.

## 4. Passive Hero (12)
| Carta | PT-BR | Efeito por aquisição | Limite |
|---|---|---|---:|
| Vitality | Vitalidade | +10% HP máximo | 5 |
| Warrior's Might | Poder do Guerreiro | +10% ATK | 5 |
| Battle Tempo | Ritmo de Batalha | +10% frequência de ataque básico (ATK SPD) | 5 |
| Swift Souls | Almas Velozes | +10% MOVE SPD | 3 |
| Extended Reach | Alcance Ampliado | +10% ATK REACH | 3 |
| Arcane Mastery | Maestria Arcana | +5 pontos percentuais de Skill CDR | 3 |
| Soul Growth | Crescimento da Alma | +20% XP coletiva recebida por herói | 3 |
| Iron Will | Vontade de Ferro | +5 pontos percentuais de redução de dano recebido | 3 |
| Vanguard | Vanguarda | +20% HP máximo de heróis melee | 2 |
| Marksman's Focus | Foco do Atirador | +20% dano do ataque básico de heróis ranged | 2 |
| Sacred Devotion | Devoção Sagrada | +20% cura produzida pelas habilidades dos heróis | 2 |
| Giant Slayer | Matador de Gigantes | +15% dano causado por heróis contra chefes | 3 |

Efeitos durante a run inteira, em heróis presentes e futuros, sem persistência entre runs. Aquisições idênticas somam linearmente, não de forma composta; carta sai do pool no cap. Para especializações, melee/ranged é classificação explícita do ataque básico da classe, não inferida pela posição atual. Sacred Devotion afeta cura das habilidades de heróis, não cartas ativas ou level up. Soul Growth mantém XP coletiva igual por herói elegível e aceita XP fracionária ou acumulador equivalente, sem arredondamento por morte que anule o bônus. Invocações não são heróis recrutados; sua interação com modificadores será definida no resolver, sem duplicar efeitos. Redução de dano e Skill CDR devem respeitar limites globais configuráveis aprovados (Skill CDR 50%, redução de dano 60%; ver [Mastery Tree 3.0](mastery-tree.md)). Composição aditiva do mesmo atributo e ordem geral aprovadas em [Mastery Tree 3.0](mastery-tree.md); auditar integração e escopos antes de implementar. Não duplicar ATK SPD ou confundir frequência com redução percentual de intervalo.

## 5. Passive Tower (6)
| Carta | PT-BR | Efeito por aquisição | Limite |
|---|---|---|---:|
| Fortification | Fortificação | +15% HP máximo da torre | 5 |
| Tower Might | Poder da Torre | +15% dano da torre | 5 |
| Rapid Fire | Disparo Rápido | +10% frequência de ataque da torre | 5 |
| Watchtower | Torre de Vigia | +10% alcance de ataque da torre | 3 |
| Reinforced Walls | Muralhas Reforçadas | +5 pontos percentuais de redução de dano recebido pela torre | 3 |
| Sacred Repairs | Reparos Sagrados | Regenera 0,5% do HP máximo da torre por segundo | 2 |

Acúmulo linear e duração até fim da run. Sacred Repairs usa tempo de simulação ativo; verificar risco de trivializar hordas iniciais. Aumento de HP máximo por passivas (herói/torre) preserva HP absoluto perdido: novo HP = novo máximo − (máximo anterior − HP anterior), limitado ao intervalo válido; não equivale à cura integral de level up. Não ressuscitar heróis mortos nem restaurar torre destruída.

## 6. Hero Recruitment (14)
| Tier | Cartas individuais (uma por classe) |
|---|---|
| T1 | Reincarnate Knight, Reincarnate Archer, Reincarnate Mage, Reincarnate Assassin |
| T2 | Reincarnate Guardian, Reincarnate Barbarian, Reincarnate Cleric, Reincarnate Firemage, Reincarnate Bard |
| T3 | Reincarnate Paladin, Reincarnate Lancer, Reincarnate Druid, Reincarnate Necromancer, Reincarnate Alchemist |

Cada carta identifica a classe e reencarna exatamente um herói de nível 1, XP 0, aplicando melhorias permanentes e passivas da run. Duplicatas permitidas; não exigir descoberta/despertar anterior. Sem XP retroativa. Utilizar spawn válido comum, sem moeda ou oferta de loja.

## 7. Soul Contract (3)
| Carta | Resultado |
|---|---|
| Common Soul Contract | 1 herói aleatório T1 |
| Rare Soul Contract | 1 herói aleatório T2 |
| Epic Soul Contract | 1 herói aleatório T3 |

Resolver automaticamente, sem moedas, oferta de loja ou abertura manual. Contratos de cartas independem dos desbloqueios permanentes. Peso-base de categoria igual ao recrutamento específico (15 vs 15), conforme Resource vigente. Classe elegível sorteada uniformemente dentro do tier como baseline de cartas; não mudar preços/pesos da loja por consequência. Tiers de contrato exatos.

## 8. World Events — fora do catálogo de cartas
World Events não são cartas nem opções da Soul Bar. Os quatro eventos ocorrem exclusivamente de forma natural, segundo [World Events 1.1](world-events.md). Seus ícones permanecem disponíveis para o HUD de eventos.

## 9. Sorteio e pesos contextuais
**Revisão aprovada em 17/12/2026 — ofertas homogêneas por grupo.** Cada oferta contém exatamente três opções e uma única escolha gratuita, sem cronômetro ou reroll. Primeiro selecionar o grupo, depois sortear as cartas elegíveis conforme os pesos existentes. Não mesclar grupos.

| Grupo | Categorias | Probabilidade base |
|---|---|---:|
| Recruitment | Hero Recruitment, Soul Contract | 30% |
| Enhancement | Active Offensive, Active Support, Passive Hero, Passive Tower | 70% |

A primeira oferta usa sorteio normal. Após duas ofertas Enhancement consecutivas, a próxima oferta viável de Recruitment é obrigatória. Contar ofertas completas apresentadas, inclusive as da fila, não seleções ou reconsultas; resetar contador ao apresentar Recruitment e ao iniciar nova run. Se Recruitment não puder formar uma oferta válida, gerar Enhancement e manter garantia pendente. Se apenas Recruitment for viável, oferecê-lo. Se nenhum grupo for viável, não gerar oferta parcial, não misturar e não consumir limiar.

Sortear três IDs distintos sem reposição quando possível; caso Recruitment tenha menos de três IDs distintos e pelo menos um contrato elegível, esgotar opções distintas e completar slots apenas com contratos elegíveis, que podem repetir (inclusive três Common). Não repetir herói específico nem cartas Enhancement. Sem contratos elegíveis e com menos de três IDs de herói, Recruitment não é viável. Escolher somente uma carta, inclusive quando IDs se repetem; classe do contrato sorteada no consumo. Preservar reservas de spawn, caps, pesos, tiers, fila e IDs.

### Modificadores da probabilidade do grupo

Preservar o ajuste de exército HAR-04 e Pact of Rebirth. Aplicar ambos às chances relativas de Recruitment: p = (0,30 × fator) / (0,70 + 0,30 × fator), onde fator = multiplicador de exército × multiplicador da relíquia (1,20 quando equipada). Base e máximo de ofertas Enhancement consecutivas são configuráveis em `data/cards/offer_balance.tres`. Com fator neutro e ambos os grupos sempre viáveis, a garantia eleva a frequência de Recruitment de 30% base para aproximadamente 45,66% a longo prazo.

| Heróis vivos recrutados | Multiplicador vigente HAR-04 |
|---:|---:|
| 0 | ×5 |
| 1 | ×4 |
| 2 | ×3 |
| 3–5 | ×2 |
| 6–10 | ×1,5 |
| 11–15 | ×1 |
| 16+ | ×0,75 |

| Circunstância | Cartas afetadas | Multiplicador |
|---|---|---:|
| HP médio dos heróis vivos abaixo de 40% | Divine Healing, Sacred Ground | ×2 |
| Todos os heróis vivos com HP cheio | Divine Healing, Sacred Ground | ×0,25 |
| Torre abaixo de 30% de HP | Tower Restoration | ×3 |
| Torre com HP cheio | Tower Restoration | ×0,25 |

Sem condição ativa, multiplicador 1. HP médio é média das frações HP atual/máximo dos vivos, não média absoluta. Não aplicar modificadores de HP a toda categoria de suporte. Convenção técnica para implementar os pesos por carta sem viés pelo tamanho do catálogo: distribuir o peso da categoria entre as cartas elegíveis proporcionalmente aos seus pesos internos de referência (iguais por padrão, ou via tier para recrutamento); aplicar multiplicadores contextuais individuais e usar a soma resultante como peso efetivo da categoria. O sorteio interno usa essas mesmas contribuições. Categorias sem opção elegível têm peso zero. Assim, sem modificadores, o peso-base da categoria é preservado independentemente da quantidade de cartas elegíveis. Recalcular por slot. Esta normalização detalha a proposta aprovada; validar com simulações de distribuição e playtest, não confundir pesos condicionais com chances de obter uma carta em uma oferta inteira.

### Tier condicional para recrutamento e contrato
| Depth | T1 | T2 | T3 |
|---|---:|---:|---:|
| I | 75% | 20% | 5% |
| II | 60% | 30% | 10% |
| III | 45% | 40% | 15% |
| IV | 30% | 45% | 25% |
| V | 20% | 40% | 40% |

Aplicar após a categoria sorteada; renormalizar tiers sem opções elegíveis restantes, escolher classe uniformemente no tier para recrutamento específico. Para contrato, cada tier corresponde a um único ID; a classe só é sorteada quando o contrato é consumido. T3 possível desde Depth I, independente da loja.

### Elegibilidade
- Remover carta passiva no limite de aquisições; remover recrutamento que exceda eventual limite de equipe (ainda não definido).
- Sem heróis vivos, suporte que exige heróis fica inelegível; passivas de heróis continuam elegíveis por afetarem futuros recrutamentos. Torre com HP cheio não torna Tower Restoration inelegível, apenas reduz seu peso. Heróis com HP cheio reduzem peso de cura, sem exclusão obrigatória.
- Não confundir baixa utilidade circunstancial com impossibilidade estrutural. Aplicar garantia de grupo Recruitment conforme acima; sem garantia de tier ou categoria específica. Enhancement mantém três opções distintas em estados legais (efeitos ofensivos disponíveis mesmo preventivamente). Quando Recruitment não puder preencher três opções, preservar garantia pendente e usar Enhancement. Somente contratos elegíveis podem repetir como fallback; sem reroll infinito ou descarte silencioso de progresso.
- Fim de run encerra ofertas e efeitos, sem novas cartas. Peso/cap/frequência configuráveis.

## 10. Fluxo de interface e pausa
Soul Bar completa → simulação pausada → três cartas estáveis → selecionar uma → animação de consumo → retomar simulação → executar automaticamente o efeito ativo. Nenhuma mira ou confirmação adicional. Preservar passivas, recrutamento e contratos automáticos, excedentes, fila sequencial e atualização de capacidade uma vez por escolha. Com escolhas acumuladas, preservar pausa e ordem; registrar efeitos ativos uma única vez e ativar quando a simulação for retomada; reavaliar elegibilidade conforme as resoluções existentes. Não abrir cartas após fim da run, não guardar habilidades, não criar inventário. Todos os relógios de gameplay respeitam pausa; cancelar efeitos pendentes no fim da run sem perda de recompensa permanente legítima. UI exibe nome, arte, descrição, categoria e stacks quando aplicável.

## Integração com relíquias
[Relic System 1.0](relic-system.md): Ancient Grimoire +25% dano Active Offensive, Astral Prism +20% raio das cartas ativas com raio, Echo of Eternity +25% duração de efeitos temporizados (sem alterar intervalo de pulso; aplicar apenas pulsos inteiros válidos), Ashen Lantern −10% limiar de cada Soul Bar (sem reduzir recompensa de Ashes), Pact of Rebirth ×1,20 nas chances relativas do grupo Recruitment (sem garantir por si só uma oferta, categoria ou tier; garantia geral independente da relíquia). Ashen Chalice +25% cura recebida normal por heróis. Soulbound Ring modifica XP coletiva. Usar snapshot pré-run e modificadores compartilhados, atualizar textos com valores efetivos e preservar pausa e excedente. Nenhum equipamento durante a run.

## Integração com Mastery Tree
[Mastery Tree 3.0](mastery-tree.md): Soul Attunement I/II −5% limiar por etapa, Spell Power I/II +10% dano de carta ofensiva por etapa, Blessed Recovery +10% cura de carta de suporte, Expanded Magic +10% raio de carta com área. Somar percentuais de mesmo atributo com relíquias, sem gasto de Ashes ou alteração do número de cartas. Redução total do limiar limitada a 30%. Soul Wisdom +15% XP coletiva. Ver resolver e caps.
 
## 11. Validação e balanceamento
48 IDs previstos no catálogo de design em seis categorias; confirmar contagem por categoria, efeito real, alvo/geometria, limite e acumulação por carta; testar classes melee/ranged, recrutamento posterior, XP fracionária, HP perdido, regeneração, cooldown independente, buffs idênticos, sobreposição de áreas e ausência de status não autorizados nos comuns. Simular distribuição de pesos por profundidade e estado de combate, exclusão de cap/duplicatas e ausência dos quatro IDs de evento, três opções elegíveis, inexistência de garantia contextual e contratos exatos. Verificar ativação sem mira, clique duplo, pausa real, excedente, fila e derrota/vitória. Hero Lab usa lógica real e não concede progresso permanente. Medir recrutamento vs passivas (risco de recrutamento dominar cedo), dano/tempo de chefes, capacidade de recuperação e desempenho de áreas. Valores de dano, cura, alcance, duração, cap e pesos são aprovados como baseline para playtest, não balanceamento final. Limites globais e composição de atributos seguem sujeitos à especificação; eventos têm documentação independente.


## P14.3 — Ajuste experimental da capacidade da Soul Bar (14/12/2026)

Conforme relato do Codex, playtest isolado usa capacidade inicial 10 e incremento por escolha concluída +5 (baseline anterior +10). Fórmula sem modificadores: limiar n = 10+5*(n-1), acumulado = 10n+5*n*(n-1)/2. Seed 704: Mid 165 Ashes, escolhas 5→7 e perdas 4→0; Late 96 Ashes, escolhas 4→5 e perdas 0→0; Early 14 Ashes, uma escolha, sem repetição pois abaixo do segundo limiar em ambos os incrementos. Confirmar reduções efetivas/condições do runner para reproduzir contagens Mid/Late; fórmulas de composição, caps, excedente, pausa e fila não devem mudar. Não inferir 15–25 escolhas em jornada completa a partir de janelas parciais; somente Early chegou ao terminal. Ajuste candidato ao aceite, ainda não substitui decisão de design aprovada +10 na especificação principal. P14.3 parcialmente validada; aguarda complemento/decisão explícita do desenvolvedor. [Plano Operacional](operational-development-plan.md). Sem migração real.


## P14.3 — Confirmação dos modificadores e parecer final (14/12/2026)

Conforme dados existentes confirmados pelo Codex, Mid teve redução efetiva de −15% (Soul Attunement I + Ashen Lantern), 165 Ashes e 5→7 escolhas; 8ª escolha no incremento +5 requer 187 Ashes acumuladas. Late teve −20% (Soul Attunement I–II + Ashen Lantern), 96 Ashes e 4→5 escolhas; 6ª requer 108. Valores coerentes com a curva cumulativa e reduções previstas. Primeiro limiar 10, incremento experimental +5 mantido; não alterar fórmula de composição, cap de 30%, excedente, pausa ou fila. Parecer favorável ao ajuste e aceite P14.3, sem extrapolar para 15–25 escolhas em jornada completa. A especificação principal permanece +10 até decisão explícita do desenvolvedor; ajuste +5 validado em playtest, aguarda aceite. [Plano Operacional](operational-development-plan.md).


## P14.3 — Aceite e oficialização da Soul Bar (14/12/2026)

O desenvolvedor aprovou integralmente P14.3 e oficializou capacidade inicial 10 Ashes e incremento +5 por escolha concluída. Substitui a curva +10 anterior; manter histórico para reprodução de baseline, sem modificar outras regras ou parâmetros. Evidência amostral não comprova pacing de jornada completa. P14.4 autorizada exclusivamente para desempenho e estabilidade, sem novo balanceamento. [Plano Operacional](operational-development-plan.md). Sem migração real.

## Atlas de ilustrações das cartas (15/12/2026)

As 31 cartas de efeitos ativos/passivos têm mapeamento visual em [Card illustrations atlas](card-illustrations.md) e [manifesto JSON](card-illustrations-manifest.json): 4 × 8 células de 64 × 64, índices 0–30 ocupados e 31 vazio. Heróis e contratos usam assets separados. Esta referência não altera o catálogo, os efeitos ou o estado de implementação.


## Time Distortion — nova carta experimental (15/12/2026)

Estado: implementação experimental disponível pelo F5, com aceite pendente. Esta seção especifica a exceção de controle global Time Distortion. Não autoriza a reintrodução de um framework de status. Black Hole e Freeze foram relatados pelo desenvolvedor como implementados e com bom desempenho, sem queda de FPS percebida; não há benchmark independente nesta revisão. Freeze e Black Hole substituem as cartas anteriores conforme a seção 2.

| Propriedade | Baseline experimental configurável |
|---|---|
| ID novo | time_distortion (adaptar à convenção vigente, sem alterar IDs existentes) |
| Categoria | Active Offensive |
| Alcance | Arena inteira; sem raio ou mira |
| Duração | 6s de simulação ativa, contados a partir da aplicação real da distorção |
| Velocidade de locomoção dos comuns | Valor absoluto de 5 px/s, independentemente da velocidade original |
| Chefes | 15% da velocidade normal de locomoção, sem mudar sua IA |
| Dano | Nenhum |
| Reaplicação | Renovar duração efetiva, sem multiplicar lentidão |
| Visual | Overlay roxo semitransparente; vinheta/pulso sutis opcionais; aberração cromática opcional desligada por padrão |

**EN:** Stops time for regular enemies and (almost) for bosses for 6s.

**PT-BR:** Pausa o tempo dos inimigos comuns e (quase) dos chefes durante 6s.

- Ativação automática ao retomar a simulação após seleção/consumo da carta, preservando a fila de escolhas existente. Afeta inimigos presentes e futuros durante a duração. Durante o efeito, comuns e chefes não iniciam ataques. Habilidades já iniciadas pelos chefes ficam suspensas até o efeito acabar. Projéteis em voo seguem seu trajeto. A caminhada dos comuns acompanha a velocidade reduzida. Heróis, aliados e torre mantêm comportamento normal.
- Um único estado/tempo de expiração por arena, consultado no loop de movimentação existente E11. Nenhum node, timer, status, busca espacial ou material novo por inimigo. Restaurar velocidade original automaticamente quando inativo. Freeze (imobilização) tem prioridade; Black Hole mantém deslocamento forçado aprovado e não recebe multiplicador adicional. Preservar E08.1, colisões, congestionamento e limites de movimento.
- Filtro visual sobre cenário, torre e inimigos; heróis, invocações aliadas e HUD mantêm cores normais. Reutilizar camadas existentes quando possível; preservar ordenação/oclusão entre personagens, hit flash e Freeze. Evitar SubViewport adicional ou múltiplas passagens; alternativa barata de modulação compartilhada quando necessária. Não alterar gameplay para resolver a apresentação. Aberração cromática leve apenas como opção, desligada por padrão; sem blur, distorção pesada ou luzes extras. Limpar filtro no fim do efeito/run e respeitar pausa.
- Echo of Eternity modifica duração conforme resolver vigente. Sem raio ou dano, não recebe modificadores desses atributos. Preservar pesos de categoria (20 para Active Offensive, soma geral 95), adicionar uma carta ao sorteio interno existente, sem remover cartas ou criar categoria. Catálogo alvo 48 IDs, 7 ofensivas e 31 efeitos ativos/passivos; Atlas atualizado com 31 ilustrações; Time Distortion usa frame 30.
- Hero Lab e partida real usam a mesma implementação. Expor duração, velocidade absoluta dos comuns, fator de movimento dos chefes, cor, opacidade e opções de filtro na Godot. Validação manual F5: inimigos de velocidades distintas, novos spawns, chefes, interação com Freeze/Black Hole, pausa, reaplicação, cleanup, heróis/HUD sem filtro e desempenho em cenários existentes de centenas de comuns. Meta de 500 a 60 FPS permanece sujeita a validação quantitativa; não afirmar desempenho sem medição. Sem migração de saves, sem avanço de etapa sem aceite.

## Card Showroom e localização (15/12/2026)

[Galeria HTML](cards/index.html) · [Catálogo bilíngue de 48 cartas](cards/catalog.md) · [Dados JSON usados pela galeria](cards/catalog.json). Atualizar estes dois catálogos na mesma revisão de textos, efeitos ou assets e manter as regras deste MD coerentes. O showroom é referência visual e de design, não simulação ou prova do runtime. Sete VFX ofensivos associados conforme [catálogo bilíngue](cards/catalog.md); demais previews aguardam assets e definições.

## Revisão das sete cartas ofensivas — textos aprovados (15/12/2026)

Design aprovado; alterações no runtime pendentes. Preservar 48 cartas e pesos. Inferno e Arrow Rain são substituídas por Fire Tornado e Skeleton Army, sem novas cartas adicionais; preservar IDs internos quando necessário. Parâmetros complementares sugeridos, não fixados pelo aceite dos textos: Thunderstrike 1s entre raios; Fire Tornado 30 px/s, raio horizontal 60 px, retarget 0,5s; Black Hole redução de 30% sobre a velocidade atual. Validar valores e compatibilidade de invocação antes do aceite de runtime. Preservar proporção elíptica, tempo ativo, E11 e regras não alteradas. Fire Tornado: pulsos a cada 0,4s até 5s, reavaliar alvos; não inventar pulso extra. Skeleton Army: seis unidades idênticas às do Necromancer, posições em anel ao redor da torre. VFX em `cards/vfx/`: usar arquivo real `meteor-shower.png` (solicitado como meteor-strike.png), thunderstrike.png, fire-tornado.png, freeze.png (pés da torre + elipse azul em fade), black-hole.png (cresce e encolhe), summon.png (seis pontos), time-distortion.png (acima da torre na ativação, antes da distorção; ver revisão de 16/12/2026). Manter demais efeitos atuais de Time Distortion, com duração base vigente de 6s. Textos finais em [catalog.md](cards/catalog.md) e [catalog.json](cards/catalog.json). Artes definitivas dos frames 2 e 5 conferidas no atlas atualizado.

## Skeleton Army — invocação e animação compartilhada (15/12/2026)

A carta invoca exatamente seis esqueletos aliados, um por cada VFX `summon.png`, distribuídos uniformemente ao redor da torre em pontos válidos de chão. A distribuição segue a perspectiva elíptica existente. Os dois pontos superiores e seus portais/unidades aparecem atrás da torre; os quatro restantes na frente. Ordenar pela posição dos pés/ponto de chão, sem forçar z-index global dos summons; preservar ordenação durante a movimentação. Spawn sincronizado ao momento de materialização do VFX, sem duplicar unidades; o frame 8 (base zero) do showroom é apenas referência visual, configurável no runtime. Reutilizar a mesma unidade do Necromancer, perseguir inimigos próximos, atacar autonomamente; não é herói. O limite de dois da habilidade do Necromancer não restringe o grupo de seis da carta. Atributos e vida útil seguem o contrato existente do summon; para a origem carta sem invocador, usar referência configurável de Necromancer nível 1 (proposta de baseline sujeita à validação), sem criar herói real. Especificação exata dos sprites e estados em [Hero Animation System — summon necro_skeleton](hero-animations.md#summon-necro_skeleton--15122026). Design e showroom atualizados; integração in game e aceite pendentes.

## Refinamento visual das demonstrações de controle (15/12/2026)

Registro histórico, substituído pela revisão de 16/12/2026 abaixo. O showroom continua sendo referência visual, não prova de runtime.

## Refinamento das cinco cartas ofensivas — 16/12/2026

**Design aprovado pelo desenvolvedor.** Os valores abaixo constituem baselines configuráveis para o Codex; não comprovam a implementação ou o aceite in game. Esta revisão prevalece sobre parâmetros e sequências conflitantes de 15/12. Preservar as 48 cartas, seis categorias, pesos, modificadores aplicáveis e demais mecânicas vigentes.

### Posicionamento automático próximo à torre

| Carta | Semieixo horizontal mínimo | Semieixo horizontal máximo | Seleção |
|---|---:|---:|---|
| Black Hole | 180 px | 320 px | Maior concentração dentro do anel permitido; fallback aleatório válido |
| Meteor Shower | 0 px | 250 px | Primeiro: maior concentração; demais: aleatória |
| Thunderstrike | 0 px | 250 px | Primeiro: maior concentração; demais: aleatória |

Usar coordenadas do mundo, centro no ponto de chão da torre, proporção vertical compartilhada (0,5 por padrão), independência de câmera/zoom/resolução. Para amostragem uniforme na superfície elíptica, sortear ângulo uniforme e raio horizontal r = sqrt(r_min² + u × (r_max² − r_min²)), u uniforme entre 0 e 1. Validar limites da arena e demais critérios existentes. Tentativas limitadas; fallback jamais viola o anel ou usa o centro da torre para Black Hole. A região delimita o **centro de ativação**, não a área de dano; não aplicar modificadores de raio de dano automaticamente à região de posicionamento. Não exibir região de ativação durante gameplay normal; debug opcional. Não adicionar colisões ou consultas por frame. Meteor Shower mantém oito meteoros a cada 0,75s; Thunderstrike mantém 7s e a cadência atual. Ambos podem atingir perto da torre.

### Black Hole

Duração base 6s (antes 8s), intervalo 0,5s, 12 pulsos após o primeiro intervalo até t=6s; preservar dano por pulso (baseline documentada 0,75), velocidade de atração e raio efetivos atuais. Centro lógico fixo no anel, nunca sobre a torre. Manter regras de alvos, chefes e interação Freeze. Elipse roxa semitransparente no chão representa a área real; núcleo do VFX black-hole.png levita acima dos inimigos, com offset vertical independente da geometria. Preservar crescimento, loop e redução de escala, fade da área sem prolongar gameplay.

### Time Distortion

Duração base 6s (antes 7s), preservar parâmetros e restrições de ataque atuais, aliados e torre normais. Relógio time-distortion.png acima da torre **antes** da aplicação; reduzir velocidade de reprodução em aproximadamente 25% (18 FPS se a configuração anterior for 24 FPS). Nos últimos 25% do relógio, iniciar filtro roxo e aplicar a distorção. Contar 6s completos a partir dessa aplicação; relógio termina com o efeito já ativo. No encerramento, restaurar comportamento imediatamente e dissipar filtro suavemente; não reproduzir relógio de saída. Respeitar duração efetiva com modificadores, pausas e reaplicações. Configurar frame de ativação, FPS e fades.

### Freeze

Preservar 5s, +20% de dano recebido, tint azul, consulta inicial e imunidade de chefes. Bloquear movimentação e início/conclusão de ataques dos comuns congelados; impedir hits pendentes desses ataques, sem acumulá-los ao descongelar. Não criar sistema genérico de status. Projéteis já independentes devem seguir a regra vigente, sem inventar novos comportamentos. Aumentar a área em 15% sobre o raio atual do runtime (incremento adicional ao refinamento anterior), sem alterar proporção elíptica; deslocar freeze.png mais 12 px para baixo em relação ao offset atual, na base inferior da torre. Conferir a geometria e o alinhamento visual no F5. O aumento anterior proposto era 15%; se ambos forem aplicados desde a baseline histórica de 200 px, o raio resultante é 264,5 px antes de modificadores. Não presumir que os dois incrementos já foram implementados; confirmar no runtime e evitar reaplicá-los a cada carregamento.

### Validação

Usar Hero Lab e partida real com a mesma lógica. Verificar anel e regiões permitidas, ausência de ataques de congelados, duração efetiva/pulsos, antecipação do relógio, correspondência da geometria visual, pausas, limpeza e desempenho. Preservar E11/E08.1, sem migração, alterações de outras cartas ou avanço automático. Registrar valores finais observados no runtime no relatório do Codex. [Showroom](cards/index.html) · [Catálogo bilíngue](cards/catalog.md) · [JSON](cards/catalog.json).

## Refinamento de Meteor Shower e Thunderstrike — 17/12/2026

Design aprovado. Substitui a regra de sorteio integral de 16/12. Em cada ativação, o primeiro impacto prioriza o centro válido que atinge a maior quantidade de inimigos vivos e elegíveis dentro do raio de dano efetivo da carta. Os centros candidatos ficam na elipse de ativação de 250 px em torno da torre (semieixo horizontal; proporção vertical compartilhada, 0,5 por padrão). Se não houver inimigos atingíveis a partir de um centro válido, sortear também o primeiro impacto nessa elipse. Os impactos seguintes são aleatórios, com distribuição uniforme em área e dentro dos mesmos limites. Não exigir que o centro coincida com a posição da torre nem de um inimigo. Validar os limites em todos os candidatos, refinamentos e fallbacks, sem depender da câmera. Reutilizar a seleção de concentração existente apenas uma vez por ativação; não consultar concentrações a cada impacto ou frame.

Meteor Shower mantém 8 impactos separados por 0,75s; Thunderstrike mantém 7s, intervalo de 1s atualmente observado no Resource. Preservar dano, raio de efeito, modificadores, sincronização de impacto, pausa e limpeza. Região de posicionamento independente do raio de dano. Black Hole mantém o anel de 180–320 px e demais correções de 16/12. Implementação e aceite pendentes; auditoria estática de 17/12 encontrou ausência das restrições no runtime publicado. Validar concentração inicial, ausência de alvos, impactos seguintes, bordas e independência de câmera em testes focais.

## Entrega de ofertas por grupo — 17/12/2026

Código publicado: https://github.com/patrck-dev/ashen-souls/commit/90edb45362368be283503406be613e9933e09d66. [Relatório](relatorios/2026-12-17-card-offer-groups.md). Revisão estática e modelo independente aprovados; testes Godot, balanceamento em partida e aceite F5 pendentes.

## Apresentação das cartas de recrutamento e brilho — 17/12/2026

Nas cartas de heróis individuais, colorir exclusivamente o nome localizado da classe no título e na descrição conforme o tier real do catálogo: T1 branco (#ffffff), T2 azul (#8dc8ee), T3 roxo (#d4a4e3). Preservar texto creme restante, fonte, escala, layout e tags. Não alterar Soul Contracts. Brilho de hover/seleção desenhado como superfície preenchida de cantos arredondados atrás da arte, independente do alpha do PNG. Código publicado no [commit d4279f78](https://github.com/patrck-dev/ashen-souls/commit/d4279f78fa3401af1cf421404511398dace5e53f); revisão estática concluída, validação visual F5 e testes Godot pendentes.

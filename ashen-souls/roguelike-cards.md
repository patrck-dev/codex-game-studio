# Ashen Souls — Soul Bar, Roguelike Cards & Active Spells 1.1

**12/12/2026 — Direção aprovada; implementação pendente.** [Master GDD](index.html) · [Ashes](ashes-system.md) · [Soul Contracts](soul-contracts.md).

## Soul Bar
Barra de Almas no topo do HUD, com preenchimento progressivo sem números: não exibir Ashes atuais na barra, capacidade, limiar, quantidade faltante ou contagem numérica de nível da barra. O saldo de recursos pode aparecer separadamente. A cada limiar, pausar simulação e oferecer exatamente três cartas distintas; escolher exatamente uma, sem custo, sem limite de tempo e sem reroll inicialmente.
- Cada inimigo comum concede 1 Ashes. Cada Ashes alimenta igualmente a recompensa permanente e o progresso temporário da barra, sem gasto permanente ao escolher carta.
- Aumento inicial aprovado: +10 Ashes na capacidade por escolha concluída. Capacidade inicial de 10 Ashes adotada como hipótese de playtest (a confirmar em jogo); ambas configuráveis e não visíveis na UI. Para escolha n, limiar individual = capacidade inicial + (n−1) × incremento. Com 10/+10: 10, 20, 30, 40...; total cumulativo = 5 × n × (n+1).
- Excedente preservado; múltiplos limiares processados sequencialmente enquanto a simulação permanece pausada. Não desperdiçar Ashes nem debitar novamente ao resolver cartas. A capacidade cresce uma vez por escolha, não por carta oferecida.
- Meta anterior de 15–25 escolhas por jornada completa permanece referência provisória de pacing, não obrigação de spawn ou limite. Aferir em jogo com recompensas de 1 Ashes e ajustar curva/densidade das hordas em conjunto; não inflar atributos ou introduzir hordas durante chefes para atingir a meta.
- Ashes do baú intermediário (10 no baseline) alimentam a barra; confirmar recompensa pausada primeiro, resolver escolhas acumuladas (incluindo mira) antes da transição. Reconciliação final apenas para recompensa permanente; não abrir cartas após vitória ou derrota.
- Preenchimento suave, brilho de coleta, feedback de proximidade do limiar e efeito visual/sonoro de conclusão; sem contagem numérica na Soul Bar. Ver [Ashes System 1.2](ashes-system.md) e [Boss System](boss-system.md).

## Categorias
| Tipo | Efeito |
|---|---|
| Active Offensive | Dano direcionado pelo mouse (ex.: chuva de meteoros) |
| Active Support | Cura/buff em área direcionados pelo mouse |
| Passive Hero | Buff dos heróis durante a run |
| Passive Tower | Buff da torre durante a run |
| Specific Hero | Reencarnação imediata de classe identificada |
| Soul Contract | Reencarnação automática de um herói do tier do contrato, sem custo de moedas |
| Event | Desencadeia evento no mundo |

Exemplos não são catálogo definitivo. Três opções distintas por oferta; cartas podem repetir em ofertas posteriores se elegíveis. Evitar opções estruturalmente impossíveis (efeito atingiu cap, recrutamento impossível, evento incompatível); não confundir isso com uma opção circunstancialmente pouco útil. Ponderação contextual por chances, nunca garantia ou imposição de categoria: favorecer heróis/contratos quando há poucos ou nenhum herói, reduzir chance de cura quando todos estão saudáveis, favorecer recuperação de torre crítica quando elegível. Pesos, condições, limites, stacking, fallback de pool e catálogo serão definidos exclusivamente na etapa de cartas. Não implementar regras de chances agora. Rare e Epic Contracts podem aparecer nas cartas independentemente dos desbloqueios da loja, permitindo conhecer e posteriormente despertar heróis de tiers superiores ao atingir nível 5. Desbloqueio da loja controla somente compra pré-run. Probabilidades por profundidade a definir. Não confundir categoria de carta, tier fixo do herói ou dificuldade do chefe.

## Estados e fluxo
Combate → limiar → escolha pausada → (passiva, herói, contrato ou evento: aplicar uma vez) ou (ativa: esconder cartas e permanecer pausado em modo de mira). No modo de mira, indicador de área acompanha cursor; clique em posição válida conjura uma única vez e retoma simulação, salvo outra escolha já enfileirada. Clique inválido não consome a carta. Não permitir drag/reposicionamento simultâneo. A regra de cancelamento/retorno à escolha e aplicação de efeitos temporizados deve ser detalhada antes de implementação; não deixar jogador preso nem perder escolha. Pausar tempo de simulação, relógios, movimentação, ataques, skills, cooldowns, buffs, eventos temporizados, spawns e deslocamento das Ashes; manter UI, cursor e resolução da escolha operantes. Não armazenar habilidades ativas nem criar inventário/atalhos para elas: uso imediato após mira válida.
Habilidades do jogador não substituem básicos ou especiais automáticos; ATK SPD continua exclusivo dos básicos e Skill CDR dos especiais. Passivas de cartas não persistem entre runs. Usar resolver de combate compartilhado, inclusive para áreas persistentes; não reintroduzir status negativos removidos dos comuns sem nova decisão.

## Aceite futuro
3 opções distintas e elegíveis, nenhuma garantia contextual de categoria, escolha única mesmo com duplo clique, pausa efetiva de combate/cooldowns/spawns, excedente e múltiplos limiares corretos, nenhuma compra com moeda por carta, mira bloqueia drag, confirmação única, aplicação real dos buffs/dano/cura, nenhum efeito permanente indevido, nenhuma carta após término. Catálogo orientado a dados, textos localizados e efeitos reais testáveis.

# Ashen Souls — Soul Bar, Roguelike Cards & Active Spells 1.0

**12/12/2026 — Direção aprovada; implementação pendente.** [Master GDD](index.html) · [Ashes](ashes-system.md) · [Soul Contracts](soul-contracts.md).

## Soul Bar
Barra de Almas no topo do HUD. Cada absorção de Ashes pela torre soma seu valor ponderado ao progresso temporário e à recompensa permanente; preencher a barra não gasta moeda. A cada limiar, pausar simulação e apresentar exatamente três cartas; escolher exatamente uma. Limiar crescente, excedente preservado e escolhas acumuladas processadas sequencialmente. Curva e frequência a balancear. Ashes de baú de chefe intermediário também alimentam a barra; confirmar recompensa pausada primeiro, resolver escolhas acumuladas (incluindo mira) antes de iniciar a transição. Não abrir cartas após vitória/derrota. Ver [Boss System 1.0](boss-system.md). Reconciliar drops na conclusão da run somente para recompensa permanente, sem abrir cartas após fim da batalha.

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

Exemplos não são catálogo definitivo. Cartas devem ser elegíveis no estado da run, evitando opções sem efeito. Pesos, raridades das cartas (se houver), limites, stacking e catálogo dependem de especificação. Não confundir categoria de carta, tier fixo do herói ou dificuldade do chefe.

## Estados e fluxo
Combate → limiar → escolha pausada → (passiva, herói, contrato ou evento: aplicar uma vez) ou (ativa: esconder cartas e permanecer pausado em modo de mira). No modo de mira, indicador de área acompanha cursor; clique em posição válida conjura uma única vez e retoma simulação, salvo outra escolha já enfileirada. Clique inválido não consome a carta. Não permitir drag/reposicionamento simultâneo. A regra de cancelamento/retorno à escolha e aplicação de efeitos temporizados deve ser detalhada antes de implementação; não deixar jogador preso nem perder escolha. Pausar o tempo de simulação, mantendo UI e cursor operantes.
Habilidades do jogador não substituem básicos ou especiais automáticos; ATK SPD continua exclusivo dos básicos e Skill CDR dos especiais. Passivas de cartas não persistem entre runs. Usar resolver de combate compartilhado, inclusive para áreas persistentes; não reintroduzir status negativos removidos dos comuns sem nova decisão.

## Aceite futuro
3 opções válidas, escolha única mesmo com duplo clique, pausa efetiva de combate/cooldowns/spawns, excedente e múltiplos limiares corretos, nenhuma compra com moeda por carta, mira bloqueia drag, confirmação única, aplicação real dos buffs/dano/cura, nenhum efeito permanente indevido, nenhuma carta após término. Catálogo orientado a dados, textos localizados e efeitos reais testáveis.

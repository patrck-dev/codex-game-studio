# Ashen Souls — Soul Contracts 1.0

**12/12/2026 — Direção aprovada; implementação pendente.** Substitui Hero Packs, matriz de pares classe/raridade, modificadores de raridade individual e abertura manual. Ver [Sanctuary/UI legado](sanctuary-ui-recruitment.md) e [Master GDD](index.html).

| Contrato | Moedas | Resultado exclusivo | Pool atual |
|---|---:|---|---|
| Common | 3 | 1 herói T1 | Knight, Archer, Mage, Assassin |
| Rare | 5 | 1 herói T2 | Guardian, Barbarian, Cleric, Firemage, Bard |
| Epic | 7 | 1 herói T3 | Paladin, Lancer, Druid, Necromancer, Alchemist |

O tier é propriedade fixa da classe. Não existe raridade individual, 42 variantes ou modificadores de HP/ATK por raridade. Cada contrato sorteia uma classe elegível do tier correspondente; pesos por classe ainda não definidos. Duplicatas podem coexistir como unidades independentes, com XP próprio. Novas classes serão classificadas posteriormente.

**Assets visuais:** [especificação, inventário e dependências técnicas](resources-rewards-visual-assets.md).

## Loja e preparação
Começar com 5/5 moedas, 2 ofertas Common pagas, Rare/Epic desbloqueados progressivamente pela Mastery Tree. Manter limites de ofertas, uma compra por slot, sem renovar ao alternar abas. Preservar sequência de oito desbloqueios anterior (Rare, Common, Rare, Epic, Rare, Common, Rare, Epic), resultando em 4 Common / 4 Rare / 2 Epic; verificar catálogo local e salvar sem duplicação. Capacidade de moedas aumenta via árvore; curva aprovada Reserves I–VII: 5 → 7 → 9 → 11 → 13 → 15 → 17 → 20. Compra de capacidade soma o delta ao saldo sem renovar estoque; compra de oferta adiciona apenas slot novo. Ver [Mastery Tree 3.0](mastery-tree.md). Restaurar saldo e renovar ofertas após término de run por vitória ou derrota. Compras devem validar desbloqueio, oferta e saldo atomicamente.
Inventário Próxima batalha reserva contratos comprados. Utilização automática, sem etapa manual de abrir pacote: no fluxo de preparação da próxima batalha, resolver cada contrato exatamente uma vez, mostrar o herói reencarnado e permitir Batalhar após resolver todos. Preservar spawn válido e início explícito da simulação. Direção de layout em [Sanctuary UX/UI 2.0](sanctuary-ux-ui.md); não revelar resultado aleatório antes de resolução da preparação.
Cartas que oferecem contratos reencarnam automaticamente o herói durante a run, sem gastar moeda ou oferta da loja; Rare/Epic são elegíveis independentemente do desbloqueio da loja, inclusive desde Depth I. A distribuição condicional T1/T2/T3 por profundidade e os pesos contextuais estão aprovados em [Roguelike Cards 1.2](roguelike-cards.md). Peso-base de categoria de contratos 15, recrutamento específico 10; sorteio de classe uniforme dentro do tier como baseline das cartas. Carta de herói específico é distinta do sorteio.
Os upgrades de chance de tier superior por pacote deixam de ter efeito válido; revisar/substituir, sem criar chance de sair do tier do contrato. Não apagar compras nem debitar novamente; refund do valor originalmente pago após auditoria e mapeamento; não inventar valor. Ver [Mastery Tree 3.0](mastery-tree.md). Revisar reservas legadas, descobertas e raridade nos saves, impedindo rerrolagem e perdas injustificadas.

## Aceite futuro
Compra/consumo único; tier exato em todos os caminhos; 5 moedas e duas ofertas iniciais; limites e desbloqueios corretos; sem compra sem saldo ou duplicação; nenhuma abertura manual; contratos de carta sem cobrança; heróis no nível 1; inexistência de raridade individual no catálogo, runtime, UI e save ativo; preservar histórico e validar migração.

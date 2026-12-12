# Enemy Catalog & Balance 1.0 — classificação inicial

**Status:** classificação e tipos de ataque de inimigos comuns aprovados em 12/12/2026; valores individuais de balanceamento pendentes. Especificação de design, não comprovação de implementação.

Referências: [Bestiário](mobs/), [Enemy System 2.0](enemy-system-2.md), [Run Progression](run-progression.md), [Master GDD](index.html).

## Inimigos comuns

Enemy Level é o nível fixo do catálogo, distinto do nível registrado no spawn e da profundidade da run. A relação final entre níveis, composição de hordas e profundidade será especificada no balanceamento de progressão.

| Level | Enemy | Attack Type |
|---:|---|---|
| 1 | Mushroom Monster | Melee |
| 1 | Goblin Warrior | Melee |
| 1 | Skeleton Crawler | Melee |
| 2 | Goblin Archer | Ranged |
| 2 | Skeleton Warrior | Melee |
| 2 | Undead Hound | Melee |
| 3 | Goblin Assassin | Melee |
| 3 | Kobold Archer | Ranged |
| 3 | Bone Spider | Melee |
| 4 | Goblin Mage | Ranged |
| 4 | Skeleton Dagger Thrower | Ranged |
| 4 | Spiked Toad | Melee |
| 5 | Orc Warrior | Melee |
| 5 | Skull Crab | Melee |
| 5 | Cursed Scarecrow | Melee |
| 6 | Skeleton Butcher | Melee |
| 6 | Skeleton Chain Whipper | Melee |
| 6 | Coffin Slug | Melee |
| 7 | Headless Warrior | Melee |
| 7 | Branch Golem | Melee |
| 7 | Plague Doctor | Ranged |
| 8 | Werewolf | Melee |
| 8 | Evil Treant | Melee |
| 8 | Sorcerer | Ranged |
| 9 | Frost Wraith | Ranged |
| 9 | Lantern Wraith | Ranged |
| 9 | Crystal Beast | Melee |
| 10 | Purple Insect Demon | Melee |
| 10 | Skeletal Bishop | Ranged |
| 10 | Spectral Jellyfish | Melee |

Total: 30 comuns, 21 Melee e 9 Ranged.

## Regras de ataque aprovadas

- Melee: ataque corpo a corpo contra um alvo próximo.
- Ranged: ataque à distância curta contra um alvo; todos os nove tipos compartilham inicialmente um único padrão configurável de alcance. Esse alcance deve ser menor que o de um herói arqueiro. Não confundir Ranged com artilharia de longo alcance.
- Não definir alcances individuais nem valores numéricos definitivos antes de playtests. Ajustes específicos serão decididos pelo desenvolvedor após testes no jogo.
- Não há ataque AoE dos inimigos comuns nesta etapa; isso não altera ataques em área de heróis nem regras de chefes.
- Preservar o comportamento de avanço em direção à torre e combate a alvos próximos conforme Enemy System 2.0. Compartilhar lógica entre run e Hero Lab.

## Atributos pendentes

HP máximo, ATK, MOVE SPD, intervalo de ataque e alcance de ataque ainda serão balanceados. Não alterar o baseline do runtime nesta etapa. Raio de detecção e colisão permanecem parâmetros técnicos existentes. Chefes mantêm especificação e runtime próprios; seus atributos não são definidos aqui.

# Enemy Catalog & Balance 1.0 — baseline para playtest

**12/12/2026 — níveis e tipos dos comuns aprovados; atributos numéricos propostos para teste, não implementados nem validados.**

Referências: [Bestiário interativo](mobs/), [Enemy System 2.0](enemy-system-2.md), [Run Progression](run-progression.md), [Master GDD](index.html), [Hero Basic Attacks](hero-basic-attacks.html).

## Premissas de balanceamento

- Enemy Level é fixo no catálogo e distinto do nível registrado no spawn, nível do herói e profundidade da run. Não define automaticamente a onda ou composição de spawn.
- Referência: heróis T1 documentados com HP 4–5 e ATK 2–3; T3 com HP 9–10 e ATK 4–5. Baseline pensado para hordas, não duelos. HP cresce mais que ATK; velocidade e cadência refletem perfil, não aumentam linearmente por nível.
- ATK é dano por ataque (aceita frações); HP em pontos, MOVE SPD em pixels/s, intervalo em segundos e alcance em pixels do mundo. DPS teórico = ATK / intervalo, sem considerar movimento, alvo, projétil ou proteção.
- Alcance inicial de referência comum: Melee 32 px; Ranged 64 px (curta distância, menor que o Archer; validar com alcance efetivo do runtime). Configurar globalmente por tipo, sem exceções nesta fase. Valores não são medição do jogo. Preservar convenção geométrica do alcance vigente.
- Todos os comuns atacam um único alvo; Ranged utiliza projétil, sem kiting, área, habilidades especiais ou efeitos negativos. Preservar IA, colisão, E08.1 e runtime compartilhado com Hero Lab.
- Não aplicar qualquer multiplicador de atributos por Enemy Level, tempo, profundidade, poder do jogador ou spawn. Usar a ficha fixa de cada inimigo e controlar apenas sua entrada pelo Enemy Director. Regra aprovada em [Run Progression 1.1](run-progression.md); números seguem baseline proposto, sem validação. Não alterar runtime nesta entrega.

## Inimigos comuns

| Level | Enemy | Attack Type | HP Max | ATK | MOVE SPD | ATK Interval | ATK Range | Perfil |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 1 | Mushroom Monster | Melee | 2 | 0.5 | 35 | 1.1 | 32 | Frágil |
| 1 | Goblin Warrior | Melee | 3 | 0.7 | 45 | 1 | 32 | Equilibrado |
| 1 | Orc Warrior | Melee | 3 | 0.8 | 40 | 1.2 | 32 | Brutamontes |
| 2 | Goblin Archer | Ranged | 2 | 0.7 | 40 | 1.2 | 64 | Atirador |
| 2 | Skeleton Warrior | Melee | 4 | 0.8 | 38 | 1.1 | 32 | Resistente |
| 2 | Werewolf | Melee | 3 | 0.7 | 72 | 0.8 | 32 | Ágil |
| 3 | Goblin Assassin | Melee | 3 | 0.9 | 68 | 0.8 | 32 | Ágil |
| 3 | Kobold Archer | Ranged | 3 | 0.9 | 45 | 1.15 | 64 | Atirador |
| 3 | Bone Spider | Melee | 4 | 0.8 | 52 | 0.95 | 32 | Equilibrado |
| 4 | Goblin Mage | Ranged | 3 | 1.2 | 38 | 1.3 | 64 | Conjurador |
| 4 | Skeleton Dagger Thrower | Ranged | 4 | 1 | 48 | 1 | 64 | Atirador |
| 4 | Spiked Toad | Melee | 5 | 1.1 | 38 | 1.15 | 32 | Resistente |
| 5 | Skeleton Crawler | Melee | 5 | 1 | 55 | 0.9 | 32 | Ágil |
| 5 | Skull Crab | Melee | 7 | 1 | 34 | 1.1 | 32 | Resistente |
| 5 | Cursed Scarecrow | Melee | 5 | 1.1 | 52 | 0.95 | 32 | Equilibrado |
| 6 | Skeleton Chain Whipper | Melee | 6 | 1.3 | 44 | 1 | 32 | Equilibrado |
| 6 | Coffin Slug | Melee | 9 | 1.3 | 30 | 1.2 | 32 | Resistente |
| 6 | Spectral Jellyfish | Melee | 7 | 1.4 | 46 | 1.1 | 32 | Equilibrado |
| 7 | Headless Warrior | Melee | 8 | 1.7 | 43 | 1.15 | 32 | Brutamontes |
| 7 | Branch Golem | Melee | 11 | 1.6 | 30 | 1.3 | 32 | Resistente |
| 7 | Plague Doctor | Ranged | 6 | 1.5 | 42 | 1.25 | 64 | Conjurador |
| 8 | Undead Hound | Melee | 8 | 1.5 | 65 | 0.85 | 32 | Ágil |
| 8 | Evil Treant | Melee | 12 | 1.9 | 32 | 1.35 | 32 | Resistente |
| 8 | Sorcerer | Ranged | 7 | 1.9 | 38 | 1.35 | 64 | Conjurador |
| 9 | Frost Wraith | Ranged | 8 | 1.8 | 49 | 1.15 | 64 | Conjurador |
| 9 | Lantern Wraith | Ranged | 9 | 2 | 40 | 1.3 | 64 | Conjurador |
| 9 | Crystal Beast | Melee | 14 | 2.1 | 36 | 1.3 | 32 | Resistente |
| 10 | Skeleton Butcher | Melee | 13 | 2.5 | 38 | 1.25 | 32 | Brutamontes |
| 10 | Purple Insect Demon | Melee | 11 | 2 | 70 | 0.9 | 32 | Ágil |
| 10 | Skeletal Bishop | Ranged | 9 | 2.4 | 36 | 1.45 | 64 | Conjurador |

Total: 30 comuns, 21 Melee e 9 Ranged.

## Chefes — referência provisória

Os oito chefes do catálogo têm níveis de ameaça sugeridos e um perfil numérico inicial de ataque básico melee. Não define a ordem real de aparição, caveiras, habilidades ou o Demon Lord final. Boss mantém runtime próprio; os valores abaixo não substituem as suas mecânicas atuais.

| Level | Boss | Attack Type (básico) | HP Max | ATK | MOVE SPD | ATK Interval | ATK Range | Perfil |
|---:|---|---|---:|---:|---:|---:|---:|---|
| 3 | Varkhan, the Crimson Executioner | Melee | 24 | 1.5 | 35 | 1.5 | 48 | Carrasco |
| 4 | Ghorvak, the Bone Devourer | Melee | 32 | 1.8 | 40 | 1.45 | 48 | Predador |
| 5 | Morghast, the Profane Root | Melee | 42 | 2 | 30 | 1.6 | 48 | Colosso |
| 6 | Zyrax, the Abyssal Stinger | Melee | 50 | 2.2 | 48 | 1.4 | 48 | Predador |
| 7 | Dolmorr, the Herald of the Final Bell | Melee | 64 | 2.6 | 30 | 1.7 | 48 | Colosso |
| 8 | Nethrion, the Soul Warden | Melee | 76 | 2.8 | 34 | 1.55 | 48 | Carcereiro |
| 9 | Aureth, the Fallen Saint | Melee | 90 | 3 | 45 | 1.3 | 48 | Duelista |
| 10 | Thal’Zerath, the Profane Inquisitor | Melee | 110 | 3.2 | 38 | 1.45 | 48 | Inquisidor |

## Validação futura

Testar no Hero Lab com T1, T2 e T3, alvos únicos e hordas mistas; medir tempo para matar, perdas de heróis, pressão na torre, contribuição dos Ranged e desempenho com 100/300/500 comuns. Comparar alcance com Archer real, revisar ataque de múltiplos inimigos sobre um herói e manter o alvo de 60 FPS. Ajustar individualmente só após evidências. Não alterar economia, saves ou progressão durante testes.

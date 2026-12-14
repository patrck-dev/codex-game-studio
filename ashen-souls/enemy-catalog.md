# Enemy Catalog & Balance 1.2 — classificação e Enemy Director

**12/12/2026 — níveis, tipos, atributos fixos, distribuição por profundidade, perfis e Threat Cost aprovados; atributos numéricos preservados como baseline para playtest, não implementados nem validados.**

Referências: [Bestiário interativo](mobs/), [Enemy System 2.0](enemy-system-2.md), [Run Progression](run-progression.md), [Master GDD](index.html), [Hero Basic Attacks](hero-basic-attacks.html).

## Premissas de balanceamento

- Enemy Level é fixo no catálogo, distinto de nível do herói e profundidade da run. Determina elegibilidade no pool e Threat Cost inicial; não é multiplicador de atributos nem nível dinâmico de spawn.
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

Total: 30 comuns, 21 Melee e 9 Ranged. [Bestiary 1.0](bestiary-system.md) registra mortes por ID de espécie e uma passiva permanente por marco de 5.000 (configurável); não altera atributos, spawns ou drops. Chefes contabilizados separadamente, sem passivas iniciais.

## Enemy Director — composição e orçamento de ameaças (aprovado)

Cada inimigo comum conserva a mesma ficha de atributos em qualquer profundidade; o nível é uma classificação fixa de ameaça. O catálogo possui inicialmente 30 tipos, três por nível, 21 Melee e nove Ranged. Os números das fichas permanecem baseline para playtest, sem alteração nesta revisão.

| Depth | Níveis predominantes (novos) | Níveis secundários | Pool regular total |
|---|---|---|---:|
| I | 1–2 | — | 6 tipos |
| II | 3–4 | 1–2 | 12 tipos |
| III | 5–6 | 3–4 | 12 tipos |
| IV | 7–8 | 5–6 | 12 tipos |
| V | 9–10 | 7–8 | 12 tipos |

Introduzir seis novos tipos por profundidade; manter os níveis da profundidade imediatamente anterior como secundários. Níveis mais antigos não fazem parte do pool ordinário, mas eventos específicos podem usar pools próprios. [World Events 1.0](world-events.md) autoriza grupos finitos de Cursed Altar (até 9) e Abyssal Portal (6/8/10/12/15, pools L2–3/L4–5/L6–7/L8–9/L9–10). Não alterar atributos, respeitar cap global; spawns internos são exceção controlada, nunca durante chefes. Treasure Goblin é entidade especial de fuga (HP 12, MOVE SPD 65), não comum do catálogo; não modificar IA comum. Inimigos sobreviventes de etapas anteriores não desaparecem. Não aplicar a matriz a chefes nem a invasões futuras.

Durante os 240 s de Horde Phase, variar gradualmente frequência, quantidade e pesos de seleção: primeiro introduzir o menor nível novo junto com o pool secundário; depois favorecer esse nível; misturar os dois novos; por fim favorecer o maior nível novo com maior pressão. Na Depth I começar com L1 e introduzir L2 progressivamente. Exemplo Depth III: 0–60 s L3/L4 + introdução L5; 60–120 s predomínio L5; 120–180 s L5/L6; 180–240 s predomínio L6. Janelas são referência de pacing, não trocas abruptas; pesos e cadência exatos a calibrar. Aos 240 s surge o chefe conforme Run Progression e cessa o spawn ordinário.

### Perfis de composição
Cinco famílias de ameaça: Equilibrado (atributos intermediários, incluindo o frágil Mushroom Monster), Ágil (movimento/ataques frequentes), Resistente (HP elevado, movimento lento), Brutamontes (dano elevado e ataques mais lentos), Atirador (Ranged, incluindo conjuradores). As etiquetas históricas Frágil e Conjurador permanecem descritivas dentro das respectivas famílias, sem introduzir perfis mecânicos adicionais. Não alterar nenhuma ficha ou criar IA própria por perfil. Melee/Ranged são os únicos tipos de ataque dos comuns: alvo único, sem habilidades especiais, sem kiting, sem área ou status negativos; preservar Lightweight Enemy System.

### Threat Cost / Threat Budget
Cada tipo possui um custo interno de ameaça positivo, inicialmente igual ao Enemy Level (1–10). Enemy Director utiliza orçamento de ameaça crescente por tempo de hordas e profundidade, selecionando somente tipos elegíveis e compondo grupos dentro do orçamento disponível. Exemplo de 20 pontos: 20 L1, 10 L2, 4 L5 ou 2 L10, somente se o nível for elegível; não supor equivalência real de dificuldade. A combinação pode misturar níveis e perfis. Custo individual configurável para futura calibração, sem alterar atributos e sem ser moeda ou informação necessária ao HUD. Não escalar orçamento pelo poder do jogador; somente eventos futuros poderão variar conforme progresso permanente.

Taxa de orçamento, intervalo de emissão, pesos, limite de entidades, tratamento de excedente/limite de capacidade e pontos de spawn serão especificados/calibrados antes da implementação. Não criar dívida ilimitada de spawns nem despejar reforços represados ao retomar após chefe ou pausa. Respeitar limites técnicos; meta de 500 comuns a 60 FPS em combate completo permanece meta de medição, não cap definido.

### Recompensa de Ashes
Cada inimigo comum derrotado concede exatamente 1 objeto coletável de valor 1 Ashes, independentemente do nível, profundidade, momento do spawn ou poder do jogador. Esta decisão substitui o potencial crescente por Enemy Level da revisão 1.1. Não criar cores/raridades/probabilidades de drop. Valor configurável para playtest, separado do Threat Cost (inicialmente igual ao nível). Controlar o pacing da Soul Bar pela quantidade/frequência e composição das hordas em conjunto com os limiares. Não introduzir cristais. Coleta automática e crédito único, inclusive comuns de eventos. Goblin especial concede 15 Ashes totais conforme World Events, não 15+1; não incluir entre os 30 comuns. Ver [Ashes & Hero Souls 1.2](ashes-system.md).

### Aceite adicional
Testar elegibilidade de cada profundidade, progressão gradual, composição mista, custo e orçamento, ausência de multiplicadores, interrupção durante chefes, recompensa independente do momento de spawn e proteção contra acúmulo de spawns. Testar Hero Lab com os mesmos resolvers sem afetar saves. Medir composição, densidade, Ashes/min, tempo para matar, dano à torre e perdas de heróis por profundidade. Números e pacing final continuam sujeitos a playtest.

## Chefes — classificação aprovada e atributos provisórios

Os oito chefes regulares têm classificação por caveiras aprovada e atributos numéricos provisórios de ataque básico melee. Depth I/II: Lesser (1); III: Greater (2); IV: Supreme (3); V: Demon Lord garantido, com baseline aprovada em P14.1 (ver ficha abaixo). Consultar [Boss System 1.0](boss-system.md) para seleção, habilidades, HUD e recompensas. Boss mantém runtime próprio; números abaixo não substituem mecânicas atuais. Level histórico de ameaça é referência editorial, não multiplicador nem regra de seleção.

| Level | Boss | Caveiras | Attack Type (básico) | HP Max | ATK | MOVE SPD | ATK Interval | ATK Range | Perfil |
|---:|---|---:|---|---:|---:|---:|---:|---:|---|
| 3 | Varkhan, the Crimson Executioner | 1 | Melee | 24 | 1.5 | 35 | 1.5 | 48 | Carrasco |
| 4 | Ghorvak, the Bone Devourer | 1 | Melee | 32 | 1.8 | 40 | 1.45 | 48 | Predador |
| 5 | Morghast, the Profane Root | 1 | Melee | 42 | 2 | 30 | 1.6 | 48 | Colosso |
| 6 | Zyrax, the Abyssal Stinger | 2 | Melee | 50 | 2.2 | 48 | 1.4 | 48 | Predador |
| 7 | Dolmorr, the Herald of the Final Bell | 2 | Melee | 64 | 2.6 | 30 | 1.7 | 48 | Colosso |
| 8 | Nethrion, the Soul Warden | 2 | Melee | 76 | 2.8 | 34 | 1.55 | 48 | Carcereiro |
| 9 | Aureth, the Fallen Saint | 3 | Melee | 90 | 3 | 45 | 1.3 | 48 | Duelista |
| 10 | Thal’Zerath, the Profane Inquisitor | 3 | Melee | 110 | 3.2 | 38 | 1.45 | 48 | Inquisidor |

## Validação futura

Testar no Hero Lab com T1, T2 e T3, alvos únicos e hordas mistas; medir tempo para matar, perdas de heróis, pressão na torre, contribuição dos Ranged e desempenho com 100/300/500 comuns. Comparar alcance com Archer real, revisar ataque de múltiplos inimigos sobre um herói e manter o alvo de 60 FPS. Ajustar individualmente só após evidências. Não alterar economia, saves ou progressão durante testes.


## Demon Lord — ficha aprovada P14.1 (14/12/2026)

Chefe final especial, sem atribuir nível de ameaça ou caveiras regulares. Melee: HP 200, ATK 3,5, MOVE SPD 35 px/s, intervalo básico 1,50 s, alcance 56 px. Fase única, dois especiais (Abyssal Meteor e Abyssal Burst), prioridade ao herói recrutado vivo mais próximo; torre somente sem heróis vivos. Atributos fixos/configuráveis de playtest, não balanceamento definitivo. [Boss System — P14.1](boss-system.md) contém geometrias, cadências e regras. P14.2 autorizada exclusivamente em perfil isolado; P14.3–P14.5 não autorizadas.

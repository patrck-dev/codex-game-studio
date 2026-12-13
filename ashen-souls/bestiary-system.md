# Ashen Souls — Bestiary & Monster Mastery 1.0

**12/12/2026 — Sistema aprovado pelo desenvolvedor; implementação e validação pendentes.** [Master GDD 0.28](index.html) · [Enemy Catalog](enemy-catalog.md) · [Lightweight Enemy System](enemy-system-2.md) · [Global Mastery Tree](mastery-tree.md) · [Galeria de referência](mobs/). O HTML de assets é referência de catálogo, não interface do jogo nem fonte de contadores reais.

## 1. Regras
Bestiary no Santuário, duas categorias Monsters (30 comuns) e Bosses (8 regulares + Demon Lord). Estado Undiscovered (0 mortes), Discovered (primeira morte), Mastered (marco de maestria atingido). Revelar ficha após primeira eliminação, mostrar silhueta/estado não descoberto antes. Um marco por espécie comum, inicialmente 5.000 eliminações, configurável por ID estável para calibrar diferenças de frequência. Total mínimo teórico 150.000 mortes de comuns, não meta obrigatória para concluir a jornada. Continuar contador após marco. Recompensa gratuita, automática, única, permanente, sem slots, nova moeda ou compra. Consolidar no encerramento normal inclusive derrota; aplicar efeitos somente na próxima run. Não alterar atributos de inimigos, frequência de spawns por poder do jogador, chances de cartas ou quantidade de Ashes por morte.

## 2. Catálogo de recompensas dos comuns
Distribuição aprovada: cinco espécies por atributo, 25 recompensas da torre e cinco dos heróis. O vínculo específico abaixo é uma proposta editorial inicial para playtest, pois o desenvolvedor aprovou as famílias e a distribuição, mas não escolheu cada par monstro/passiva. Não modificar IDs reais para corresponder a nomes exibidos; auditar mapeamento no runtime. Alterar distribuição somente com aprovação, preservando conquistas.

| Level | Monstro | Marco | Passiva | Efeito |
|---:|---|---:|---|---|
| 1 | Mushroom Monster | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 1 | Goblin Warrior | 5.000 | Tower Strength | +2% ATK da torre |
| 1 | Orc Warrior | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 2 | Goblin Archer | 5.000 | Tower Reach | +2% alcance da torre |
| 2 | Skeleton Warrior | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 2 | Werewolf | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 3 | Goblin Assassin | 5.000 | Tower Strength | +2% ATK da torre |
| 3 | Kobold Archer | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 3 | Bone Spider | 5.000 | Tower Reach | +2% alcance da torre |
| 4 | Goblin Mage | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 4 | Skeleton Dagger Thrower | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 4 | Spiked Toad | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 5 | Skeleton Crawler | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 5 | Skull Crab | 5.000 | Tower Reach | +2% alcance da torre |
| 5 | Cursed Scarecrow | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 6 | Skeleton Chain Whipper | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 6 | Coffin Slug | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 6 | Spectral Jellyfish | 5.000 | Tower Strength | +2% ATK da torre |
| 7 | Headless Warrior | 5.000 | Tower Reach | +2% alcance da torre |
| 7 | Branch Golem | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 7 | Plague Doctor | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 8 | Undead Hound | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 8 | Evil Treant | 5.000 | Tower Strength | +2% ATK da torre |
| 8 | Sorcerer | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 9 | Frost Wraith | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 9 | Lantern Wraith | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 9 | Crystal Beast | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 10 | Skeleton Butcher | 5.000 | Tower Strength | +2% ATK da torre |
| 10 | Purple Insect Demon | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 10 | Skeletal Bishop | 5.000 | Tower Reach | +2% alcance da torre |

Totais isolados ao completar: +10% HP máximo da torre, +10% ATK da torre, +10% frequência de ataque da torre, +10% alcance da torre, +10 pontos percentuais de redução de dano recebido pela torre, +5% HP máximo global dos heróis. Somar percentuais de mesmo atributo no resolver central, respeitar caps e distinção frequência/intervalo. Não aplicar bônus de HP durante a run que desbloqueia. Efeitos pequenos por espécie não são garantia de equilíbrio conjunto; medir sinergias com maestrias, cartas e relíquias. Nenhum bônus altera ficha de monstro.

## 3. Chefes
Contabilizar derrotas por ID, revelar ficha na primeira morte válida, mostrar caveiras e habilidades conforme Boss System; Demon Lord aparece com apresentação especial. Referências de marco para futura maestria: 25 por Lesser Boss, 20 por Greater, 15 por Supreme, 10 para Demon Lord, por espécie. **Escopo inicial: somente histórico e descoberta dos chefes; passivas de chefes não especificadas, não conceder.** Não exibir promessa de recompensa não definida. Treasure Goblin é entidade especial de evento, não integra os 30 comuns nem os nove chefes; não criar maestria extra nesta versão.

## 4. Registro e persistência
Serviço centralizado (nome sugerido BestiaryService), sem _process/_physics_process, sem novo Node por inimigo. Usar evento de morte lógica existente, o mesmo ponto autorizado que dispara XP/drop; não esperar Ashen Fade, não contabilizar por absorção de Ashes, não contar hits, remoção, despawn, fuga ou morte duplicada. Identificar espécie por ID imutável de dados, independente de sprite/locale. Contar qualquer fonte legítima (herói, torre, carta, invocação), inclusive comuns de eventos e reforços permitidos de chefes; cada morte uma vez. Hero Lab e diagnóstico não alteram contadores ou conquistas reais.
Manter deltas por ID em memória durante run, por exemplo Dictionary[StringName,int] ou estrutura compatível com versão Godot; não armazenar log individual de mortes nem salvar a cada kill. 30 inteiros de 64 bits = 240 bytes de dados numéricos brutos, sem overhead de estrutura; 39 = 312 bytes. Incremento esperado O(1) em média, não medição. No encerramento, transação de progressão existente consolida deltas, verifica cruzamento do marco (>=, inclusive múltiplos hits), registra IDs de recompensa única, atualiza descoberta, salva contadores e unlocks atomicamente/idempotentemente. Não aplicar duas vezes ao reabrir resultados/recarregar. Salvar versão, totais e IDs de desbloqueio junto ao perfil, não criar save paralelo. Migração de perfis antigos inicia contadores em zero se não houver dados históricos confiáveis por espécie; não inventar histórico. Se dados antigos existirem, auditar e migrar sem duplicar. Crash/abandono seguem política geral a decidir na fundação; progresso não salvo pode ser perdido, sem prometer recuperação. Não disparar save específico por morte ou milestone. Aplicar snapshot de passivas no início da próxima preparação, via resolver existente, não inserir loops por frame. Não bloquear morte/drop/XP se UI estiver fechada.

## 5. Interface
Acesso Bestiary no Santuário, visual neutro, branco/cinza, laranja nas ações e seleção, consistente com [Sanctuary UX/UI](sanctuary-ux-ui.md). Abas Monsters/Bosses, lista/galeria filtrável por nível/caveiras, seleção abre ficha com sprite oficial, nome localizado, classificação, atributos fixos, tipo de ataque, habilidades de chefe quando descobertas, total de eliminações, barra e número atual/meta para comuns, descrição da passiva e estado adquirido. Contador continua acima do marco; barra satura. Indicar descoberta/maestria nova nos resultados e na aba, sem modal ou pausa no combate. Para chefes, apenas contagem/descoberta inicialmente. Não confundir com a Soul Bar, que não tem números. A UI lê snapshot de dados; não atualizar a cada morte durante combate. Layout definitivo a validar com designer. Não modificar a galeria web nem o protótipo de UI nesta revisão.

## 6. Aceite
Testes focados: mesma morte contabilizada uma vez com todas as fontes e AoE, tipos corretos, despawn não conta, comuns de eventos contam, chefe conta separadamente, 4.999→5.000 e múltiplas mortes no mesmo tick, vitória/derrota, commit repetido, recarga e migração, contador após maestria, aplicação aditiva somente na run seguinte, caps, ausência de recompensa de chefes e isolamento do Hero Lab (pode simular unlocks sem salvar). Perfil sem dados antigos inicializa corretamente. Teste de desempenho comparável com contagem ligada/desligada no combate completo E11; objetivo de 500 comuns simultâneos a 60 FPS ainda não medido, registrar hardware, cena, entidades e frame time. Sem alegar custo zero ou FPS garantido. Requisitos e recompensas configuráveis; calibrar por taxa real de eliminação/espécie. Não exigir grind de 150.000 para validar: usar perfil de teste isolado com limiares próximos.


## Referência de produção visual
[Permanent Progression — Visual Assets 1.0](permanent-progression-visual-assets.md): inventário dos assets recebidos e orientações de reutilização. Produção gráfica concluída; integração pendente. Não altera as regras deste documento.

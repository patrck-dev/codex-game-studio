# Ashen Souls — Persistent Damage Area 1.0

**Data:** 11/12/2026. **Estado:** implementado e aprovado na E07, integrado às partidas na E09 e às maestrias na E10 do [Enemy System 2.0](enemy-system-2.md). Valores atuais são baseline de balanceamento, não balanceamento final.

## Princípio
Uma área persistente é um efeito no mundo, não um status no inimigo. A própria área guarda posição fixa, geometria/raio, origem/atribuição, dano configurado (snapshot de ATK no cast como baseline), duração, intervalo, próximo hit e limite de alvos. Usar relógio central de simulação, não Timer por alvo. Dano instantâneo e dano periódico passam pelo mesmo contrato de hit normal. Não aplicar vulnerabilidade, slow, root, stun, veneno, burn ou DoT no inimigo. Efeitos visuais independentes, sem varredura visual de todos os inimigos.

## Áreas de herói em uso

Valores base, antes de maestrias. Os tempos abaixo contam da criação da área ou do foco.

| Skill | Geometria | Impacto e pulsos | Duração |
|---|---|---|---|
| Arrow Rain | Retângulo 140 × 52 u, +8 u em Y no alvo, até cinco inimigos por pulso | Quatro pulsos de 50% do ATK a cada 0,5 s, começando em 0,5 s | 2,42 s |
| Shadow Combo | Círculo de raio 45 u, −21 u em Y no Assassin, até três por pulso | Três pulsos de cerca de 66,7% do ATK a cada 0,3 s, começando em 0,3 s | 0,92 s |
| Whirlwind | Círculo de raio 90 u, −18 u em Y no Barbarian, todos os inimigos na área | Impacto e cinco pulsos a cada 0,5 s, dividindo 100% do ATK em seis aplicações | 3 s |
| Fire Nova | Círculo de raio 70 u nos pés do alvo, até cinco por aplicação | Impacto e dois pulsos de 40% do ATK a cada 0,5 s | 1,5 s |
| Fury Attack | Faixa de 100 × 55 u, −28 u em Y, até seis por aplicação | Impacto e cinco pulsos a cada 0,2 s, dividindo 125% do ATK em seis aplicações | 1,1 s |
| Nature’s Grasp | Quatro círculos de raio 25,6 u, até oito por aplicação em cada foco | Cada foco aplica impacto e dois pulsos de 50% do ATK a cada 0,25 s | Focos iniciam em 0, 0,5, 1 e 1,5 s e duram 0,75 s cada |
| Poison Flask | Círculo de raio 50 u, até oito por aplicação. O frasco pousa 26 u abaixo da mira e a área fica centrada 30 u acima do pouso | Impacto de 75% do ATK e cinco pulsos de 35% a cada 1 s | 5 s |

F6 mostra a geometria real das áreas ativas em depuração. O visual e o ponto usado para detectar o inimigo podem ter origens distintas. Os identificadores legados de ações continuam nos dados de maestria. [Catálogo de skills](hero-skills.html) · [VFX](vfx-2.0/README.md)

## Execução
- Processar somente áreas vivas. Sem áreas nem limpeza pendente, custo próximo de zero. Consultar candidatos somente no impacto/pulso; validar vivo e geometria, escolher até o limite por critério determinístico de proximidade ao centro, desempate estável; um hit por alvo por pulso.
- Para volumes iniciais, reutilizar consultas existentes; não introduzir Spatial Hash Grid antes de evidência. Se houver muitas áreas, avaliar consultas compartilhadas na etapa apropriada.
- Regra implementada e aprovada: áreas de casts distintos causam hits independentes, inclusive sobreposição, sem multiplicadores ou status. É uma mudança de balanceamento em relação ao não acúmulo antigo; verificar composições com duplicatas e ajustar dano/limites se necessário. Não implementar deduplicação por alvo persistente nem efeitos amplificadores. Preservar sem fogo amigo.
- Ao morrer o herói, remover as áreas persistentes atribuídas a ele que usam geometria de ação. Respeitar pausa, passo lógico, reset, fim da run e atribuição de dano. Não executar pulsos após fim da área/partida; não perder pulsos válidos por frame lento.
- Habilidades de heróis mantêm seus efeitos de suporte em aliados; este sistema não altera cura, buffs, escudos ou invocação.

## Integração com cartas do jogador

Revisão vigente de design: [Roguelike Cards](roguelike-cards.md#refinamento-das-cinco-cartas-ofensivas--16122026). Fire Tornado (substitui Inferno) é área móvel: 3 de dano a cada 0,4s por 5s. Black Hole: 0,75 de dano por pulso como baseline, 0,5s de intervalo e 6s de duração (12 pulsos), raio anterior de 160 px; preservar valores atuais de dano/raio/atração. Áreas fixas ou móveis reavaliam candidatos por pulso e aplicam hits independentes. Primeiro pulso após o primeiro intervalo. Skeleton Army substitui a carta Arrow Rain, sem alterar a skill de herói homônima.

Geometria de chão: semieixo vertical de 50% do horizontal por padrão. Seleção automática, acertos, pulsos, Freeze e atração usam a mesma geometria. Astral Prism e Expanded Magic escalam ambos os eixos do raio de efeito. Região de ativação é separada: Black Hole em anel de 180–320 px em torno da torre, Meteor Shower e Thunderstrike dentro de 250 px, sem exclusão central; primeiro impacto na maior concentração atingível por um centro válido (fallback aleatório), demais aleatórios. Ver revisão de 17/12/2026 no catálogo. Coordenadas do mundo, fallback válido e tentativas limitadas; não escalar distância de ativação por modificadores de dano/raio. Black Hole tem núcleo visual elevado independentemente de seu centro lógico. Freeze é aplicado aos comuns presentes no instante de ativação, impede movimento e ataques; +20% dano recebido, raio adicional +15% sobre o atual. Sacred Ground cura instantaneamente na área. Time Distortion (6s) e suportes globais não usam raio. As exceções de controle autorizadas não reintroduzem framework genérico de status. Revisão de runtime e aceite pendentes.

## Aceite
Verificar impacto, contagens e intervalos da tabela, entrada/saída, limite e seleção, sobreposição, alvo morto, pausa, expiração, remoção/reset, atribuição e nenhuma alteração de status/vulnerabilidade. Teste manual em Hero Lab e partidas usando a mesma lógica; sem progresso permanente no Lab. Sem build/exportação ou testes automatizados longos; até 30 s por execução técnica.

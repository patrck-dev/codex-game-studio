# Ashen Souls — Persistent Damage Area 1.0

**Data:** 11/12/2026. **Estado:** implementado e aprovado na E07, integrado às partidas na E09 e às maestrias na E10 do [Enemy System 2.0](enemy-system-2.md). Valores atuais são baseline de balanceamento, não balanceamento final.

## Princípio
Uma área persistente é um efeito no mundo, não um status no inimigo. A própria área guarda posição fixa, geometria/raio, origem/atribuição, dano configurado (snapshot de ATK no cast como baseline), duração, intervalo, próximo hit e limite de alvos. Usar relógio central de simulação, não Timer por alvo. Dano instantâneo e dano periódico passam pelo mesmo contrato de hit normal. Não aplicar vulnerabilidade, slow, root, stun, veneno, burn ou DoT no inimigo. Efeitos visuais independentes, sem varredura visual de todos os inimigos.

## Baseline
| Skill | Impacto | Hits periódicos | Duração | Raio | Limite |
|---|---|---|---|---|---|
| Alchemist — Corrosive Flask | 0,75 × ATK | 0,35 × ATK a cada 1 s | 5 s | 1,75 M (70 px) | 8 por impacto/pulso |
| Druid — Nature's Grasp | 0,50 × ATK | 0,50 × ATK a cada 1 s | 2 s | 2 M (80 px) | 8 por impacto/pulso |
| Área de fogo futura | a definir | hit comum a cada 1 s | a definir | a definir | a definir |

Preservar cooldowns 7 s e 6 s respectivamente. Impacto em t=0; pulso em t=1,2,... até e incluindo a duração (5 ou 2 pulsos); não duplicar impacto em t=0. Druid seleciona concentração e cria área fixa. Alvos reavaliados a cada pulso: entra e pode receber próximo hit, sai e não recebe; não transportar dano. Firemage mantém Fireball explosiva sem burn; não criar nova área de fogo nesta etapa. Modificadores aprovados na E10: Grasp of Nature eleva o raio a 92 px; Ancient Roots eleva cada pulso a 0,60 × ATK; Concentrated Acid eleva cada pulso a 0,40 × ATK; Advanced Corrosion estende a poça a 6 s, com seis pulsos. Ver [Hero Masteries](hero-masteries.md).

## Execução
- Processar somente áreas vivas. Sem áreas nem limpeza pendente, custo próximo de zero. Consultar candidatos somente no impacto/pulso; validar vivo e geometria, escolher até o limite por critério determinístico de proximidade ao centro, desempate estável; um hit por alvo por pulso.
- Para volumes iniciais, reutilizar consultas existentes; não introduzir Spatial Hash Grid antes de evidência. Se houver muitas áreas, avaliar consultas compartilhadas na etapa apropriada.
- Regra implementada e aprovada: áreas de casts distintos causam hits independentes, inclusive sobreposição, sem multiplicadores ou status. É uma mudança de balanceamento em relação ao não acúmulo antigo; verificar composições com duplicatas e ajustar dano/limites se necessário. Não implementar deduplicação por alvo persistente nem efeitos amplificadores. Preservar sem fogo amigo.
- Preservar política existente para efeitos já lançados após morte do invocador. Respeitar pausa, passo lógico, reset, fim da run e atribuição de dano. Não executar pulsos após fim da área/partida; não perder pulsos válidos por frame lento.
- Habilidades de heróis mantêm seus efeitos de suporte em aliados; este sistema não altera cura, buffs, escudos ou invocação.

## Integração futura — cartas do jogador
[Roguelike Cards 1.2](roguelike-cards.md) aprova Inferno (2 de dano/pulso, 6 s, 85 px), Abyssal Rift (1,5/pulso, 8 s, 120 px) e Arrow Rain (3/pulso, 3 s, 75 px); pulsos a cada 1 s ativo, sem impacto extra em t=0. Dano fixo de carta, sem ATK de herói por padrão. Reutilizar contrato de áreas persistentes, hits independentes em sobreposição, geometria real e pausa; limites de alvos/áreas de cartas serão calibrados por stress test, não importar automaticamente cap 8 dos heróis. Não alterar efeitos implementados de Druid/Alchemist, nem criar status negativos nos comuns. Sacred Ground usa pulsos de cura em aliados e não aplica dano/status em inimigos. Integração planejada, não implementada.

## Aceite
Verificar impacto, exatos 5/2 pulsos, entrada/saída, limite e seleção, sobreposição, alvo morto, pausa, expiração, remoção/reset, atribuição e nenhuma alteração de status/vulnerabilidade. Teste manual em Hero Lab e partidas usando a mesma lógica; sem progresso permanente no Lab. Sem build/exportação ou testes automatizados longos; até 30 s por execução técnica.

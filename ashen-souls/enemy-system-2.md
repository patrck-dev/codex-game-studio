# Ashen Souls — Enemy System 2.0 · Lightweight Combat

**Data:** 11/12/2026. **Estado:** direção de design aprovada; implementação e balanceamento ainda pendentes. Escopo: inimigos comuns. Não recriar heróis, invocações, chefes, economia ou UI.

## 1. Objetivo
Reconstruir os comuns incrementalmente a partir do código e da cena de referência do Minimal Enemy Benchmark D (Physics Movement + Walk Animation), sem herdar automaticamente a árvore de nós, callbacks ou sistemas do inimigo legado. O benchmark manual mostrou 1.000 entidades a 60 FPS sem colisões mútuas e 2.000 a 6 FPS no hardware do desenvolvedor; não equivale a combate completo. P03.4 mostrou 500 reais a 60 FPS em movimento contínuo; combate completo/cerco ainda requer validação. Meta prioritária: 500 comuns simultâneos a 60 FPS em combate completo com distribuição física aceitável; 1.000 desejável, não bloqueia entrega. Não perseguir 2.000. Manter sprite 1×, filtro Smooth, Godot e configurações atuais.

## 2. Contrato mínimo
- Dados compartilhados por tipo: ID, sprite, HP máximo, ATK, MOVE SPD, intervalo de ataque, alcance de ataque e detecção, raio de colisão, offsets/pivô. HP, ATK, velocidade e intervalo são configuráveis; todos os comuns usam o mesmo perfil provisório inicialmente, sem diferença por aparência. Reusar um baseline comum existente para HP/ATK/velocidade/raios (registrar valores e unidades no relatório); intervalo inicial 1,0 s, futuro ajuste por tipo em torno de 1 s. Preservar escala por nível existente quando integrarmos ondas, sem criar balanceamento novo.
- Dados por instância: HP, posição, direção/facing, alvo válido, próxima tentativa de ataque, próxima busca, nível no spawn, estado vivo/morto e estado visual mínimo. Não manter status/vulnerabilidades, regeneração, DoT ou timers/nós individuais de efeitos nos comuns.
- Base física: reutilizar a rotina comprovada do benchmark D e o mínimo de nós necessários (corpo físico, shape, sprite/pivô). Não trazer dependências legadas por conveniência. Reaproveitar recursos e lógica já comprovados quando não trouxerem custo extra. Não usar atlas, shader de caminhada, ECS, pooling ou refatoração geral por antecipação.
- Um contrato de alvo/dano compatível com heróis, torre, invocações, projéteis e áreas; usar adapters estreitos quando necessários, não duplicar regras. Processamento centralizado compartilhado entre partidas e Hero Lab; nenhum scan por entidade para descobrir efeitos inativos.
- Ataques básicos e especiais dos heróis permanecem independentes, bem como suas recuperações e suporte. Chefes não são convertidos pelo Enemy System 2.0.

## 3. IA e combate
MOVING, ATTACKING (inclui espera em alcance), DEAD. Torre como objetivo padrão; detectar heróis/invocações válidos próximos no caminho conforme regra atual, reter alvo enquanto válido e dentro da regra de perseguição; ao perder alvo, retornar à torre. Reutilizar lista compartilhada de alvos aliados. Busca inicial candidata a 5 Hz, escalonada entre entidades, sem mudança da frequência da física. Preservar validação de alcance e alvo no ataque, inclusive após morte/deslocamento. Evitar AStar2D individual; tratar contorno da torre por geometria simples quando necessário. Não modificar a IA dos heróis.
Ao alcançar distância de ataque válida, parar de locomover e atacar apenas quando o intervalo de ataque vencer. Hit único por ação, por padrão no início do frame de ataque; não depender de frame visual para causar dano. Não adicionar recuperação de 0,5 s dos heróis aos inimigos. Ao perder alcance, cancelar ataque ainda não executado e voltar a mover; não resetar cadência indevidamente. Receber hit não bloqueia movimento ou ataques e não concede invencibilidade.
Colisão: inicialmente máscara equivalente à P02 do benchmark (sem comum × comum); preservar obstáculos da torre e interações necessárias aos alvos, não atravessar torre. Testar posteriormente colisão mútua original, e somente se custo/legibilidade exigirem, separação local leve. Não limitar artificialmente atacantes, não alterar alcance para esconder sobreposição. O objetivo é horda legível, não simulação física rígida a qualquer custo.

## 4. Sprites e morte
Ver [Enemy Animation System 2.0](enemy-animations.md). Todos os PNGs comuns em res://assets/runtime/enemies/ seguem grade 2×2, 160×160, células 80×80, idle/attack/hit/dead. Caminhada procedural original sobre idle. Frame de ataque temporário, hit somente visual; morte fixa frame dead até Ashen Fade escuro de 0,30 s. Morte lógica imediata, invalida alvo, remove colisão e atuação; exatamente um cristal por morte, sorteado pelo nível no spawn e coletado pelas regras de [Crystal System](crystal-system.html). Não depender de fade para drop ou contabilização. Não gerar recompensas em diagnóstico.

## 5. Dano simplificado
Hits diretos, hits em área e áreas persistentes que emitem hits comuns no relógio da própria área. Sem status negativos ou vulnerabilidades nos comuns: sem slow, root, stun, knockback, queimadura/veneno/sangramento vinculados ao alvo. Feedback de hit não é status. Ver [Persistent Damage Area](damage-area-system.md) e [Hero Skills 1.2](hero-skills.html). Preservar suporte dos aliados (cura, buff ATK/ATK SPD, escudo, invocações), pois não dependem de status nos inimigos. Manter skill CDR independente de ATK SPD. Revisar maestrias afetadas preservando IDs e custos; não resetar saves. O Firemage conserva explosão atual, área de fogo é possibilidade futura, não requisito desta migração.

## 6. Roadmap e gates
| Etapa | Escopo | Aceite |
|---|---|---|
| E01 | Cena/runtime leve baseado no benchmark D e contrato de sprites; spawn diagnóstico, caminhada original, pose de idle | 500 e 1.000 em movimento, teste manual; sem lógica de combate |
| E02 | Perfil comum, HP, API de hit e frame hit | Dano correto; hit só visual; sem status |
| E03 | Perseguição e seleção de alvos | Torre e heróis, retomada ao perder alvo |
| E04 | Ataque e frame attack | Intervalo de 1 s, um hit por ação, validação de alcance |
| E05 | Morte lógica, frame dead, Ashen Fade, cristal, remoção | Sem ataque após morte, drop único |
| E06 | Integração de ataques/skills/torre/invocações | Dano válido, sem reintroduzir legado |
| E07 | Áreas persistentes e revisão das skills afetadas | Hits na área, sem status nos comuns |
| E08 | Colisões e distribuição da horda | 500 em cerco/combate, sobreposição aceitável; 1.000 desejável |
| E09 | Ondas, progressão, Hero Lab e partidas | Gameplay real, isolamento do Lab, resultado/economia preservados |
| E10 | Maestrias afetadas e migração de dados | IDs/custos preservados, efeitos reais, nenhuma maestria nula |
| E11 | Substituição definitiva e limpeza do legado/experimentos | Apenas após aceite funcional e de desempenho |

Ordem incremental; manter legado como referência temporária, sem manter duas simulações de produção. A cada etapa, Codex faz somente validação técnica/funcional curta, máximo 30 s por execução, sem build/exportação, sem benchmark automatizado ou bateria extensa; desenvolvedor testa manualmente 500 e, quando útil, 1.000 em condições comparáveis. Não avançar sem aprovação. Registrar FPS/contagem/condições, se necessário frame time e erros; distinguir diagnóstico de combate completo. Não sacrificar jogabilidade por números. Se 500 estiver estável, não aumentar escopo apenas para atingir 1.000. Critérios finais incluem combate completo com habilidades reais, torre, heróis, colisão/distribuição e drops, não só sprites. Limpar flags P02/P03.x descartadas após migração; manter ferramentas úteis de diagnóstico. 

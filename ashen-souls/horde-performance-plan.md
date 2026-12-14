# Ashen Souls — Horde Simulation & Performance Plan 1.1

**Data:** 11/12/2026  
**Estado:** histórico P01–P03.x preservado como referência; reconstrução Enemy System 2.0 aprovada em 11/12/2026. E01–E11, incluindo E08.1, implementadas e aprovadas segundo relatórios do Codex e playtests do desenvolvedor. Aceite final em 12/12/2026; frente de reconstrução concluída.  
**Próxima etapa:** E01 — ver [Enemy System 2.0](enemy-system-2.md).  
**Contexto:** no Hero Lab, com torre invulnerável e mais de ~200 inimigos concentrados na torre, o FPS cai após algum tempo. Colisões e movimento redundante são hipóteses, não causas confirmadas.

## Atualização de direção — 11/12/2026

Os testes manuais mostraram 1.000 entidades minimalistas com física e caminhada original a 60 FPS (sem colisão entre comuns, benchmark D), 2.000 a 6 FPS nesse modo e 2.000 com movimento direto a 60 FPS. No inimigo real, P03.4 removeu varreduras de SkillVisuals e permitiu 500 a 60 FPS no cenário de movimento contínuo, segundo o desenvolvedor. A P03.3 e P03.6 reduziram trabalho redundante de corrosão/status; 1.000 inimigos reais ainda não atingiram a meta. Esses resultados não comprovam combate completo.

Direção aprovada: [Enemy System 2.0](enemy-system-2.md) e [Persistent Damage Area](damage-area-system.md). Reconstruir comuns a partir da base minimalista e eliminar status negativos/vulnerabilidades vinculados aos inimigos. Preservar suporte dos heróis e cristais. Suspender novas P03.x e antecipação de P04/P05 até necessidade demonstrada na nova arquitetura. As etapas E01–E11 e seus critérios substituem o roteiro de implementação abaixo, mantido para histórico e técnicas condicionais. Não importar automaticamente flags/experimentos do legado.

**Resultado aprovado:** E08 + E08.1 preservam colisões físicas com raio de 7 px e espera de aproximadamente 200 ms após três tentativas consecutivas bloqueadas com deslocamento inferior a 15% do esperado. Retentativas escalonadas; sem Soft Separation ou Spatial Hash Grid. O desenvolvedor relatou 60 FPS praticamente todo o tempo após E08.1 (quantidade e composição não informadas). E09 integrou partidas reais e E10 integrou as maestrias; ambas aprovadas. E11 removeu os experimentos P02/P03.x, Animation LOD, shader de caminhada e lab_performance.gd segundo o relatório do Codex. Minimal Enemy Benchmark, Stress de dano em área e Combate com inimigos comuns permanecem no Hero Lab, com comparações de colisão e congestionamento nos dois últimos cenários. A validação técnica focada passou e o desenvolvedor concedeu o aceite final em 12/12/2026, sem informar nova medição numérica. Não iniciar novas otimizações estruturais sem evidência de necessidade. A meta de 500 comuns a 60 FPS em combate completo continua sem medição final documentada.

Meta principal: 500 comuns em combate completo a 60 FPS com distribuição/colisão aceitável. 1.000 desejável, não obrigatório; não perseguir 2.000. Hardware mínimo ainda não definido. Priorizar margem futura sem sacrificar funcionalidades essenciais. **Restrições prevalentes:** Codex não gera builds/exportações, não executa benchmarks automatizados, nenhum teste técnico >30 s, nenhuma bateria extensa; playtests e medições de FPS pelo desenvolvedor. Testes longos e validação exportada anteriormente previstos abaixo são históricos e não constituem tarefas automáticas do Codex. Uma etapa por aprovação.

## 1. Objetivo e limites (referência histórica, subordinada à atualização acima)

- Meta obrigatória: 500 inimigos comuns simultâneos, com gameplay completo, a 60 FPS sustentados no hardware mínimo de referência (a definir e registrar).
- Meta desejada: 1.000 inimigos a 60 FPS; 2.000 fora do escopo atual. Nenhuma dessas capacidades está comprovada em combate completo.
- Buscar margem de processamento (idealmente custo de frame abaixo de 10 ms em teste sem cap, quando viável), sem sacrificar regras de gameplay.
- A meta de 500 atualiza o objetivo técnico de longo prazo; não altera retroativamente os critérios de aceite da entrega Display & Rendering 1.0.
- Manter Godot 4, sprites originais 1×, filtro Linear/Smooth fixo, resolução lógica 1280×720 e câmera/HUD responsivos. Não mudar configurações de vídeo, VSync, cap de FPS ou frequência de física como solução automática.
- Hero Lab deve usar a mesma simulação de combate da partida real; ferramentas de diagnóstico não alteram save, economia ou progressão permanente. Preservar ataques, skills, ATK SPD, Skill CDR, alcance, targeting, efeitos, reposicionamento, morte lógica e exatamente um cristal por inimigo morto. Bosses não recebem regras novas de separação sem aprovação.

## 2. Método de trabalho (obrigatório)

1. Auditar o runtime local e reproduzir o cenário; identificar arquitetura real, sem presumir CharacterBody2D, NavigationAgent2D ou sistemas ainda inexistentes.
2. Implementar uma única etapa por solicitação do responsável pelo projeto, em mudança isolada e reversível. Dentro da etapa, comparar cada intervenção separadamente. Não iniciar a próxima automaticamente.
3. Medir antes/depois sob condições equivalentes; validar funcionalidade, estabilidade e impacto visual. Reverter alterações sem benefício suficiente ou com regressão.
4. Registrar resultado, arquivos modificados, limitações e recomendação de próxima etapa. Estados: planejada, implementada, testada, aprovada, adiada ou revertida. Compilação não comprova validação.
5. Se a meta de 500 for atingida e a degradação temporal desaparecer, interromper a escalada de complexidade após validar combate completo. Testar 1.000 apenas para margem; não implementar todas as alternativas por obrigação. A ordem pós-P01 é indicativa e pode ser revista conforme evidência e aprovação.

## 3. Roadmap

| ID | Etapa | Gatilho | Estado inicial |
|---|---|---|---|
| P01 | FPS overlay + baseline + diagnóstico | Imediato | Planejada / autorizada |
| P02 | Revisão de layers/masks inimigo × inimigo | Evidência de colisão mútua custosa | Planejada / condicionada |
| P03 | Interromper movimento redundante em alcance | Evidência de chamadas/pressão contra torre/alvo | Planejada / condicionada |
| P04 | Spatial Hash Grid | Consultas globais ou separação precisam escalar | Planejada / condicionada |
| P05 | Soft Separation | Sobreposição excessiva após P02 ou necessidade visual | Planejada / condicionada |
| P06 | Cadência de IA e staggered updates | Busca/decisão em excesso ou picos | Planejada / condicionada |
| P07 | Centralizar processamento redundante | Overhead de callbacks, timers ou alocações comprovado | Planejada / condicionada |
| P08 | Object Pooling | Churn de criação/destruição comprovado | Planejada / condicionada |
| P09 | Renderização avançada | CPU de render ou GPU comprovadamente limitante | Planejada / condicionada |
| P10 | APIs de baixo nível / GDExtension | Limite persistente após alternativas simples | Planejada / condicionada |

Correção de leak ou acúmulo confirmado pode ter prioridade sobre P02–P10, em uma etapa corretiva própria autorizada pelo usuário.

## 4. P01 — FPS overlay e diagnóstico (entrega atual)

### 4.1 Contador de FPS

- Adicionar componente reutilizável de UI (CanvasLayer/Control/Label ou equivalente existente), independente da câmera/zoom, visível no Hero Lab e em combate real.
- Texto simples: `FPS: 60` (valor real via `Engine.get_frames_per_second()`, arredondado). Canto superior direito como padrão proposto, com margem de ~12 unidades lógicas; ajustar se houver conflito com HUD existente. Legível em 720p, 1080p, fullscreen e ultrawide; contraste discreto, sem gráficos ou efeitos caros; não capturar mouse.
- Visível por padrão durante o desenvolvimento; alternar com F3 (ação InputMap nomeada, verificar conflito e escolher alternativa documentada se necessário). Não criar nova tela nem modificar Settings nesta etapa. A escolha definitiva de exposição ao jogador em release fica em aberto.
- Atualizar o texto a cada 0,5–1 s (não recriar label, timer, tween ou recursos por frame); sem duplicar overlay após trocar cena. FPS permanece real mesmo com pausa, caso a arquitetura permita atualização independente; não alterar a pausa do jogo.
- Preservar HUD de nível e HP na torre. Não mostrar lista de heróis nem adicionar indicadores não solicitados.

### 4.2 Performance Lab mínimo dentro do Hero Lab

Reaproveitar controles existentes de spawn, reset e invulnerabilidade. Não criar cena separada ou dashboard complexo. Disponibilizar contagens 100, 200, 500 e 1.000; 2.000 opcional manual. Permitir configurar torre invulnerável e cenário reproduzível, sem alterar os atributos de gameplay. Para baseline, utilizar a arquitetura existente sem otimizações. Se a torre já possui opção de desabilitar ofensiva, usar no cenário de contagem fixa; caso não, utilizar controle exclusivamente de diagnóstico, restaurado no reset. Confirmar contagem efetiva de inimigos vivos e não confundir total gerado com simultâneos.

Registrar FPS atual/médio, frame time P95/P99 e picos (ms), tempo de física/processo, pares de colisão 2D, entidades vivas, nós/objetos, draw calls e memória quando disponíveis. Usar Godot Profiler/Visual Profiler e `Performance.get_monitor()` (ex.: TIME_PROCESS, TIME_PHYSICS_PROCESS, PHYSICS_2D_COLLISION_PAIRS); verificar disponibilidade na versão local e build, marcar N/D para valores indisponíveis. Contadores de pares não representam necessariamente todos os custos de movimento e consultas de áreas. Distinguir tempo de frame observado (intervalos de frames em relógio monotônico) de custo CPU/GPU medido no profiler; não somar tempos sobrepostos. Calcular FPS médio por frames/tempo real e, se reportar 1% low, definir método (inverso da média dos 1% maiores frame times). Usar buffer limitado de amostras ou agregação; não imprimir por frame, evitar IO contínuo. Exportar relatório simples CSV/MD ou log resumido no término, sem depender de ferramenta externa.

### 4.3 Protocolo de reprodução e isolamento

- Registrar commit, Godot, CPU/GPU/RAM, SO, renderer, resolução física, modo de janela, VSync/cap, modo editor/export, seed quando possível, contagem real, tipos/atributos, heróis, torre e efeitos ativos.
- Baseline A: horda espalhada/em movimento; B: cerco com torre invulnerável e contagem fixa; C: combate completo com heróis, habilidades, projéteis e mortes/drops. Mesma configuração ao comparar etapas. A/B podem ter contextos diferentes, mas cada comparação antes/depois repete o mesmo contexto.
- Fazer 100/200/500 por 60 s após aquecimento/chegada quando possível; cerco de 200 e 500 por 5 min e teste de 15 min para reproduzir degradação. Acompanhar evolução temporal, inclusive contagem, memória, efeitos e objetos. Testar 1.000 somente se viável. Repetir cenário relevante pelo menos 3 vezes para comparação final. Se houver travamento/risco, interromper e registrar tempo e condição.
- Executar controles A/B de diagnóstico, um por vez, somente se úteis e reversíveis: sem colisão inimigo × inimigo; sem tentativa de avanço ao alcançar alvo; sem consultas de alvo repetitivas; sem feedback de dano/VFX; sem renderização visual dos inimigos (preservar simulação). Restaurar defaults após teste. Não transformar flags temporárias em comportamento de produção nesta etapa; não usar resultados com combate alterado como aceite de gameplay.
- Investigar callbacks duplicados, timers/tweens, nós órfãos, sinais, efeitos de hit/feedback mesmo com torre invulnerável, alocações, movimento sem deslocamento, consultas globais/Area2D e possíveis custos de GPU por sobreposição. Registrar evidência, não inferir causa só pelo FPS.
- Usar o Profiler para atribuir custo; confirmar em build exportada equivalente (medidas no editor têm overhead). Para medir margem sem cap/VSync, usar configuração temporária de benchmark, restaurar valores e registrar; não introduzir settings novas. Não comparar builds com condições de sincronização diferentes.

### 4.4 Aceite P01

- FPS real, discreto e alternável no Hero Lab e partida; sem duplicação, conflito com HUD ou interferência de input; testado em mais de uma resolução.
- Reproduzir ou documentar por que não foi possível reproduzir a queda; baseline e evidências do gargalo ou hipóteses restantes, com contagem real e duração.
- Sem mudança permanente de colisões, movimentação, IA, ataques, renderização, progressão ou economia; sem arquitetura prematura.
- Entregar relatório e indicar somente a próxima intervenção recomendada. Caso execução gráfica/profiler ou hardware não estejam acessíveis, deixar comandos/passos manuais e registrar como pendente; nunca inventar métricas.
- Parar e aguardar validação do responsável antes da próxima etapa. A meta de 500 não é critério de aprovação de P01; P01 mede o estado atual.

## 5. Etapas futuras (não implementar em P01)

### P02 — Collision layers e masks
Mapear bodies, shapes, áreas, layers/masks e dependências de sinais. Testar desativar colisão física comum × comum, mantendo detecção de ataques, hitboxes, projéteis e interações necessárias com torre/heróis; não desligar todas as colisões. Permitir sobreposição parcial nesta prova. Aceite: melhora mensurável no cerco, sem perda de alvos/danos/drops ou regressão inaceitável de legibilidade. Se não melhorar, reverter. Se sobreposição prejudicar gameplay, tratar P04/P05 antes de aprovar como solução final.

### P03 — Movimento sem pressão
Em alcance válido do alvo, parar locomoção e não executar chamadas redundantes de movimento (ex.: move_and_slide) durante ataque/cooldown, preservando reação a knockback, mudança de alvo, imobilização e retomada fora do alcance. Usar geometria lógica equivalente às hitboxes; não alterar alcance nem permitir atravessar torre. Se pertinente, usar distância ao contorno em vez de centro. Animação walk depende do deslocamento efetivo conforme enemy-animations.md. Aceite: menos chamadas de movimento e custo de física, cadência e alcance preservados; sem jitter ou unidades congeladas indevidamente.

### P04 — Spatial Hash Grid
Serviço compartilhado de consultas espaciais, com células iniciais configuráveis de 64×64 unidades do mundo (não pixels de tela). Atualizar membership no movimento/spawn/morte/teleporte; remover referências inválidas. Consultar todas as células intersectadas pelo alcance e filtrar geometricamente, preservando seleção/prioridade. Comparar com busca exaustiva em testes de fronteira, células negativas, multidões densas, áreas/linhas/projéteis e remoção. Não limitar alvos válidos por orçamento visual; medir custo de atualizar e consultar a grid antes de expandir aos demais sistemas.

### P05 — Soft Separation
Separação visual/lógica leve entre comuns, sem resolução física mútua rígida. Usar consultas locais, raio/força/limites configuráveis, orçamento inicial de 8 vizinhos examinados por entidade e atualização ~15–20 Hz, ajustados por playtest. Limitar trabalho de enumeração mesmo em célula superlotada, evitando varrer todos para selecionar 8; usar amostragem rotativa ou estrutura equivalente. Não aplicar o limite a dano/targeting. Prevenir jitter e empurrão para dentro da torre; respeitar ataques/cooldowns/knockback e validar densidade/legibilidade. Não criar limite de atacantes ou slots sem decisão de design.

### P06 — IA distribuída
Se profiling justificar, reduzir consultas de novo alvo para 5–10 Hz e distribuir entidades em grupos ao longo dos frames. Manter movimento/simulação na frequência atual e validação de alvo no ataque, dano, cooldowns, skills e morte no tempo correto. Não modificar velocidade de jogo ou tempo de recuperação dos heróis. Verificar latência e aquisição de alvo, inclusive alvo morto ou deslocado.

### P07 — Processamento compartilhado
Reutilizar sistemas existentes; mover somente operações redundantes para managers/schedulers, sem ECS completo ou reescrita geral. Evitar callbacks/timers/alocações por entidade quando comprovadamente caros. Validar lifecycle, pause, reset, troca de cena e equivalência de combate.

### P08 — Object Pooling
Aplicar apenas aos tipos com churn comprovado: inimigos, projéteis, cristais, indicadores e VFX conforme evidência. Reset completo de estado, recursos, modulação, sinais, timers, colisões e membership; instâncias ociosas sem simulação ou detecção. Pool com limite de retenção configurável e limpeza. Não usar pooling para mascarar leaks; testar mortes em massa, exatamente um drop e ausência de efeitos duplicados.

### P09 — Renderização
Manter Sprite2D inicialmente. Se renderização limitar, avaliar materiais compartilhados, batching, atlas, evitar redraw/overdraw redundante e suspensão apenas de trabalho visual fora da câmera. MultiMeshInstance2D/RenderingServer somente se evidência justificar e após teste de Y-sort, animações, variedade visual, efeitos e legibilidade. Não reduzir qualidade artística por padrão.

### P10 — Escala avançada
Somente após profiling mostrar necessidade: PhysicsServer2D/RenderingServer, dados compactos, GDExtension ou processamento paralelo de dados independentes. Respeitar segurança de threads da Godot; não acessar SceneTree arbitrariamente por workers. Exigir benchmark específico e justificar custo de manutenção.

## 6. Gate de desempenho final

- Hardware mínimo e configuração de referência precisam ser definidos antes de declarar a meta cumprida. Enquanto isso, registrar o hardware do desenvolvedor e tratar os resultados como provisórios.
- Em build exportada, 500 comuns vivos simultâneos em cenário representativo de combate completo, e cerco prolongado com contagem fixa: meta 60 FPS sustentados, sem degradação progressiva. Referência operacional proposta: média >= 59,5 FPS quando limitada a 60; P95 <= 17,5 ms e P99 <= 20 ms; investigar picos recorrentes acima de 33,3 ms. Medir também sem cap quando viável para avaliar margem. Limiares são tolerâncias iniciais, não garantia de zero picos.
- Registrar tendência temporal de memória e contagem de objetos; em cenário constante, não aceitar crescimento persistente sem explicação. Testar reset/troca de cena e retorno próximo ao baseline após liberar objetos (considerar caches).
- Validar heróis, ataques, skills, invocações, mortes, coleta de cristais, torre, níveis, animações, pause, resets e isolamento de progresso do Hero Lab. Confirmar 500 em simulação real, não apenas sprites estáticos ou sistemas desligados.
- Se 500 atender aos critérios, pausar otimizações estruturais e reportar margem em 1.000; não exigir 2.000 como gate. Qualquer alteração de regra de gameplay requer aprovação separada.

## 7. Registro por etapa

| Etapa/commit | Cenário e configuração | Inimigos vivos | Duração | FPS médio | P95/P99 ms | Física/CPU/GPU | Pares/objetos/memória | Regressões | Decisão |
|---|---|---:|---|---:|---|---|---|---|---|
| P01 — baseline | Pendente | — | — | — | — | — | — | — | Planejada |

Registrar resultados antes/depois e links de relatórios; distinguir medição real de hipótese. Não sobrescrever dados históricos.

## 8. Referências

- [Master GDD](index.html)
- [Display & Rendering System 1.0](display-rendering.md)
- [Enemy Movement Animation System 1.0](enemy-animations.md)
- [Hero Animation System 1.1](hero-animations.md)
- [Hero Basic Attacks](hero-basic-attacks.html), [Hero Skills](hero-skills.html), [Crystal System](crystal-system.html)
- Godot: [Engine](https://docs.godotengine.org/en/stable/classes/class_engine.html), [Performance](https://docs.godotengine.org/en/stable/classes/class_performance.html), [Profiler](https://docs.godotengine.org/en/stable/tutorials/scripting/debug/the_profiler.html), [Physics introduction](https://docs.godotengine.org/en/stable/tutorials/physics/physics_introduction.html), [Optimization](https://docs.godotengine.org/en/stable/tutorials/performance/index.html).


## P14.4 — Gate de desempenho autorizado (14/12/2026)

P14.3 aprovada. P14.4 autorizada exclusivamente conforme [Plano Operacional](operational-development-plan.md), preservando E11/E08.1 e configuração visual vigente. Os procedimentos históricos abaixo/anteriores não autorizam reintroduzir sistemas descartados. Meta 500 comuns vivos a 60 FPS sustentados em combate completo; hardware mínimo ainda não definido. Reutilizar Hero Lab/Performance, com colisões e congestionamento ativos, combate e renderização reais, incluindo Ashes (não cristais). Minimal Enemy Benchmark e comparações A/B existentes são controles diagnósticos, não comprovação do gate. Baseline gráfica manual pelo desenvolvedor, condições reproduzíveis, contagem de vivos, FPS/frame time P95/P99, picos, memória/objetos e profiler quando necessário; referência operacional seção 6 (média ≥59,5 FPS sob cap 60, P95 ≤17,5 ms, P99 ≤20 ms). Janela de cerca de 60 s após aquecimento e inspeção temporal/reset; cerco prolongado manual apenas se pertinente. Priorizar 500, 1.000 opcional; parar se meta atendida. Codex reutiliza instrumentação e valida mudanças focadas até 30 s por execução, sem benchmark automatizado extenso, build/export ou alteração de gameplay. Otimizar apenas gargalos medidos, com comparação pareada e regressões focadas; preservar equivalência. Não confundir medição headless/fixed-fps com FPS gráfico. Validação em build exportada permanece gate posterior mediante autorização; resultados atuais condicionados ao hardware. EN-only, saves reais bloqueados, P14.5 não autorizada.


## P14.4 — Instrumentação validada tecnicamente (14/12/2026)

Conforme resumo do Codex, captura gráfica registra hardware/configuração, inimigos vivos, FPS médio, P95/P99, picos, memória/objetos. Teste 1280×720 Compatibility/RX 580: 500→499→500 comuns vivos, zero após reset; reposição e limpeza de inimigos confirmadas. Sem dados FPS/frame time ou tendência de memória, sem otimização ou ajuste de balanceamento. Não declarar meta cumprida. Baseline manual pendente: perfil descartável APPDATA/ASHEN_FIXTURE_ROOT na mesma pasta temporária vazia, tools/playtest_p04.gd em janela própria com `-- --locale=en`; Hero Lab → Performance → Combate com inimigos comuns → `Start 500-enemy combat capture`, 10 s de aquecimento + 60 s de captura com foco, `Reset and check cleanup`, encaminhar JSON indicado mesmo se interrompido. Analisar dados antes de decidir profiling/otimizações; preservar E11/E08.1 e demais invariantes. Evidência relatada, não inspeção independente. P14.4 ativa; P14.5 e migração real não autorizadas.


## P14.4 — Primeira captura manual: cerco parcial (14/12/2026)

Captura manual p14-4-combat-2026-12-14T07-45-10-98628.json analisada em 14/12/2026: i7-8700, RX 580, 32688 MiB RAM, Windows, Godot 4.7.2 conforme JSON, debug, Compatibility/OpenGL3, janela 1920×1009, VSync ativo, monitor 59,94 Hz, sem fixed-fps. Torre invulnerável, seed 704, E08.1/colisões ativos, caminhada Original, 1x/Smooth. Após aquecimento de 10 s, captura interrompida por reset aos 30,797 s (60 s previstos). 1846 frames processados/renderizados, 500 comuns vivos em todos, média 59,9408 FPS, P95 19,396 ms, P99 21,828 ms, pico 23,571 ms, zero >33,3 ms ou stall >500 ms, razão simulação/parede 1,000096. P95/P99 acima das referências 17,5/20 ms; média limitada pelo refresh, margem desconhecida. Heróis recrutados vivos min 0/média 0,237/máx 3, zero em 27/31 amostras periódicas; 14 classes no roster inicial, 17 mortes de recrutados até última amostra. Picos observados: 3 projéteis, 9 Ashes, zero áreas persistentes e invocações durante janela; 67 básicos, 7 skills, 1 summon e 141 mortes/Ashes incluem aquecimento. all_sampled_workloads_seen=false, eligible_for_vulnerable_tower_gate=false. Pares de colisão 757→1003 (máx 1013). Memória estática 121,087→121,128 MiB nas amostras, sem crescimento expressivo no intervalo curto; após reset 114,893 vs 114,689 MiB pré-carga (+0,204), nós 573→573 e objetos 4051→4045, órfãos zero; entidades/efeitos registrados zerados. Não provar ausência de leaks de longo prazo nem atribuir gargalo com monitores agregados. Evidência direta do JSON, não inspeção independente de código. Resultado parcial válido de cerco, não comprovação de combate completo sustentado.

Recomendar complemento estritamente diagnóstico: manter captura existente e cenário de cerco como referência; tornar cenário de combate completo reproduzível com equipe efetivamente ativa durante toda janela, usando mecanismos diagnósticos existentes ou reposição controlada isolada via runtime real, sem alterar atributos, IA, cadências, colisão, E11/E08.1 ou balanceamento. Registrar explicitamente política de sobrevivência/reposição e torre; manter torre invulnerável apenas como diagnóstico, não afirmar gate de torre vulnerável. Garantir carga representativa de básicos/skills, projéteis, áreas, invocações, mortes e Ashes, sem fabricar contadores. Captura gráfica manual 10 s aquecimento +60 s sem reset antecipado, 500 vivos, mesmas condições, dados de equipe/cargas e limpeza; preservar JSON interrompido. Se não for possível completar, registrar motivo. Só decidir profiling/otimização após amostra representativa; P14.4 permanece ativa, P14.5 e migração real não autorizadas.


## P14.4 — Meta vigente revisada (14/12/2026)

Em 14/12/2026, o desenvolvedor revisou a meta vigente de desempenho de 500 para 300 inimigos comuns vivos simultaneamente a 60 FPS em combate completo. A captura anterior de 500 permanece evidência histórica de cerco, não gate nem meta obrigatória. Novo diagnóstico exclusivo do Hero Lab: manter alvo de 300 comuns e 10 heróis recrutados vivos durante aquecimento de 10 s e captura gráfica manual de 60 s; reposição automática de cada baixa pela rotina real de spawn/recrutamento, respeitando posição válida, lifecycle e morte/drop únicos, sem duplicar entidades, progressão ou forçar skills. Formação fixa representativa, níveis e composição registrados, reposição determinística por vaga e classe (preferencialmente mesma classe e nível de referência), incluindo melee/ranged, suporte, Druid e Necromancer. Invocações não contam entre os 10 recrutados. Torre recebe dano e cura conforme regras vigentes, com piso de 1 HP aplicado exclusivamente no diagnóstico antes do gatilho terminal, sem invulnerabilidade geral ou reset de HP. Registrar contagens efetivas min/média/máx, tempo nas contagens-alvo, reposições e latência/falhas, HP mínimo da torre, carga de combate na janela (básicos, skills, projéteis, áreas, invocações, mortes e Ashes), FPS/P95/P99, picos, memória, objetos e reset. Não declarar cenário natural/torre plenamente vulnerável: proteção terminal e reposições são artificiais para manter carga; não mascarar lacunas. Reutilizar captura e controles existentes; preservar E11/E08.1, colisões, atributos, cadências, recovery, efeitos e Soul Bar 10/+5; sem alterações de produção, cap de spawn, balanceamento, novos sistemas ou otimizações antes da medição. Testes técnicos focados até 30 s, sem benchmark automatizado extenso, build/export ou acesso a saves reais. Captura manual em condições comparáveis às anteriores quando possível; EN-only para textos e playtests. P14.4 permanece ativa, meta 300/60 ainda não comprovada; P14.5 não autorizada. Esta decisão prevalece sobre referências anteriores de meta de 500 e cenários de torre invulnerável para o gate atual.


## P14.4 — Captura completa 300 comuns e 10 heróis (14/12/2026)

Captura manual p14-4-combat-2026-12-14T07-55-42-7884.json, analisada diretamente em 14/12/2026. Intel i7-8700, RX 580, 32688 MiB RAM, Windows, Godot 4.7.2 conforme JSON, debug, Compatibility/OpenGL3, janela 1280×720, VSync ativo e monitor 59,94 Hz, sem fixed-fps, seed 704, heróis nível 5 sem maestrias permanentes/relíquias, colisões e E08.1 ativos, caminhada Original, sprites 1x/Smooth. Roster guardian, knight, cleric, bard, druid, necromancer, paladin, firemage, archer, alchemist. Aquecimento 10 s, captura completa 60,015942 s (simulação 60 s, razão 0,999734), 3597 frames processados/renderizados, 300 comuns e 10 recrutados vivos em todos; torre 1 HP em todas as 61 amostras periódicas, com proteção terminal diagnóstica e reposições. all_sampled_workloads_seen=true; picos de 36 Ashes, 2 áreas persistentes, 5 projéteis, 2 invocações. Incluindo aquecimento: 710 baixas comuns/710 reposições, 26 mortes de heróis/26 reposições, 437 básicos, 97 skills, 12 summons, 691 Ashes absorvidas. FPS médio 59,9341, P95 17,975 ms (0,475 acima da referência), P99 19,610 ms, pico 43,441 ms, 15 frames >33,3 ms (0,417%), zero stall >500 ms. Meta de FPS médio atingida nas condições testadas, P99 dentro da referência, P95 e picos com ressalva; não afirmar aprovação integral do gate de fluidez ou margem sem VSync. Amostras agregadas registram picos de física até 31,695 ms; possível pista de investigação, não causa comprovada. Memória estática 114,185→117,160 MiB (+2,975), salto de ~2,5 MiB em torno de 12 s e relativa estabilização posterior, objetos 5395→5402, nós 1558→1565, órfãos zero. Pré-carga 108,035 MiB, 3829 objetos, 573 nós. snapshots.after_reset e reset_delta_from_preload vazios: cleanup desta captura não demonstrado. Não confundir com reset validado no cenário anterior de 500. Não comparar desempenho diretamente entre cenários com resolução e carga diferentes.

Parecer: resultado favorável ao objetivo de capacidade da P14.4, sem recomendar otimizações estruturais nem repetir captura completa. Solicitar somente Reset and check cleanup e JSON atualizado (se a arena estiver disponível), ou teste focal de limpeza isolado se o registro não puder ser complementado. Registrar picos e P95 acima da tolerância; se desenvolvedor observar engasgos relevantes, profiling direcionado antes de qualquer alteração; caso contrário, recomendar aceite explícito com ressalvas após cleanup. Não declarar ausência de leaks prolongados, hardware mínimo ou desempenho exportado; teste de estresse diagnóstico não representa jornada natural. P14.4 ativa e parcialmente validada; P14.5, produção, exportação e migração real não autorizadas. Nenhuma otimização autorizada por este registro.


## P14.4 — Aceite explícito e transferência de cleanup (14/12/2026)

Em 14/12/2026, o desenvolvedor concedeu aceite explícito da P14.4 e autorizou avançar para P14.5, sem exigir nova captura completa. Meta revisada 300 comuns vivos e 10 heróis ativos atingida em FPS médio (59,9341, 3597 frames em 60,015942 s, i7-8700/RX 580, 1280×720 Compatibility debug, VSync 59,94 Hz). P95 17,975 ms acima da referência 17,5; P99 19,610 ms dentro da referência; 15 frames >33,3 ms (0,417%), pico 43,441 ms; zero stalls >500 ms. Aceite com ressalvas: campos de cleanup do JSON final vazios; verificação focal transferida à P14.5, sem alegar limpeza comprovada nesta captura. Sem novas otimizações ou alterações de balanceamento. Não inferir ausência de leaks prolongados, margem sem VSync, hardware mínimo, desempenho exportado ou jornada natural. Preservar E11/E08.1, Soul Bar 10/+5, e reposição/piso 1 HP exclusivamente diagnósticos.

P14.5 autorizada exclusivamente para validação final, incluindo cleanup focal e isolamento do diagnóstico. Não repetir benchmark nem declarar prontidão de produção. [Plano Operacional](operational-development-plan.md).

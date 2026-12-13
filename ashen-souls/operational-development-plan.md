# Ashen Souls — Plano Operacional de Desenvolvimento 1.0

**12/12/2026 — Plano de execução proposto a partir dos dez sistemas de design aprovados.** Congelar expansão de escopo; este plano não autoriza iniciar toda a implementação de uma vez. Ordem e divisão de entregas são recomendação operacional, sujeita ao aceite do desenvolvedor. Base [Master GDD 0.28](index.html). Documentação de design não comprova runtime; auditar o projeto Godot local com Codex. O repositório codex-game-studio é documentação/referências; não presumir que contém o runtime completo.

## 1. Escopo fechado e estado
14 classes, 30 comuns, 8 chefes regulares + Demon Lord, 5 Depths de 4 min de hordas, 51 cartas (30 efeitos, 17 recrutamento/contratos, 4 eventos), 4 eventos, 20 relíquias, 42 compras globais (9.905 Ashes), 70 individuais (553 Hero Souls), 30 passivas de Bestiary. Demon Lord ainda não tem especificação de mecânicas; não inventar. E11 Lightweight Enemy aprovado pelo desenvolvedor; 500 comuns simultâneos a 60 FPS em combate completo é meta de medição, não cap nem resultado. Animações, básicos, skills, invocações, áreas, E08.1, saves e efeitos das 56 maestrias devem ser preservados até substituição validada. Sem cristais como moeda atual, sem variantes de raridade de classe, sem status negativos nos comuns, sem ondas com pausas, sem hordas regulares durante chefes. Referência navegável UI em [ui-demo](ui-demo/); dados demonstrativos não prevalecem. Fora de escopo: invasões, bosses secretos, classes/eventos/relíquias adicionais, bônus de chefes do Bestiary, novas moedas, multiplayer, expansão pós-vitória não especificada.

## 2. Método e gates
Uma etapa por vez, uma entrega pequena por prompt, podendo dividir subtarefas se risco alto. Fluxo: ler especificações → auditar código e consumidores → declarar plano de arquivos, riscos e dependências → implementar só escopo autorizado → validação técnica/funcional focada → relatório de mudanças, testes, falhas e diferenças → playtest manual do desenvolvedor → aprovação explícita → registrar estado no documento/commit. Sem avanço automático, reescrita ampla, remoção de legado antes de validação ou alteração de balanceamento sem aprovação. Preservar trabalho local não commitado. Não marcar compilação como teste funcional. Evitar criar segundo runtime de combate; adapters temporários estreitos apenas se necessários, com plano de remoção. Usar controles de teste do Hero Lab e mesmos resolvers/estado de combate, perfil isolado; nunca salvar progresso real. Seguir disciplina E11: testes focados curtos (máximo 30 s por execução quando aplicável), sem build/export ou benchmark automatizado extenso até autorização; desenvolvedor executa benchmarks manuais comparáveis. Cada etapa tem checkpoints de Git no runtime sob autorização e rollback de código, nunca apagar save para testar. O documento de progresso deve listar PLANEJADO / IMPLEMENTADO / TESTADO TECNICAMENTE / APROVADO / BLOQUEADO com evidências e SHA quando disponível.

## 3. Ordem de execução

| ID | Entrega | Dependência | Gate de saída |
|---|---|---|---|
| P00 | Auditoria e baseline | Nenhuma | inventário real, mapa de migração, riscos e baseline aprovados; sem alterar runtime |
| P01 | Contratos técnicos: catálogo, sessão, persistência, localização | P00 | IDs e contextos isolados, morte única, saves de teste, chaves en/pt-BR |
| P02 | Resolver central de atributos | P01 | equivalência legada, caps, fontes e valores fracionários verificados |
| P03 | Run state machine, Enemy Director e cinco Depths (vertical slice) | P01–02 | primeira Depth funcional, hordas contínuas, relógios, boss/transition/end |
| P04 | Soul Contracts e recrutamento | P01–03 | 3/5/7, tiers exatos, compras, preparação, duplicatas, spawn |
| P05 | Ashes, Soul Bar, escolhas e mira | P01–04 | fluxo 3→1, excedente/fila, pausa e resolução sem duplicação |
| P06 | Hero Leveling, XP e Awakening | P02–05 | XP coletiva, 1–5, cura, aura, despertar persistente e Hero Lab |
| P07 | Catálogo de cartas (47 sem eventos) | P02, P04–06 | todas as 47 verificadas, pesos/caps/condições e efeitos reais |
| P08 | Jornada e chefes regulares | P03, P05–07 | 8 chefes, habilidades, 4 baús, transições e critérios de desempenho |
| P09 | Metaprogressão e migração | P02, P04–08 | 42 globais, 70 individuais, saves preservados, compras e refund auditados |
| P10 | World Events | P03, P05, P07–08 | 4 eventos + 4 cartas, 51 total, bloqueio pré-chefe |
| P11 | Relics | P02, P08–10 | 20 efeitos, descoberta, pity, loadout e 1–4 slots |
| P12 | Bestiary completo | P01, P02, P09 | 30 passivas, 39 contadores, UI, commit único e ausência de progresso Lab |
| P13 | UX/UI integrada e localização | P04–12 | fluxo Santuário→run→resultados, todos os estados e 12 idiomas |
| P14 | Demon Lord, balanceamento, estabilização e aceite | P03–13 + design final | jornada completa, regressão e desempenho; sem expansão de conteúdo |

P03 usa vertical slice e integra o chefe existente como referência provisória, sem inventar Demon Lord ou alterar chefes sem especificação; P08 completa as cinco profundidades regulares até a entrada final, P14 fecha vitória real. Captura de Bestiary inicia em P01 e persiste antes de P12, se o contrato de encerramento real estiver ativo; passivas e UI somente P12. P09 precede a implementação das relíquias, mas os nós de slot devem permanecer desabilitados/ocultos até existir efeito real em P11 (não vender nó inerte). Etapas podem ter UI funcional mínima; P13 integra acabamento, não posterga testes de UX. Gates de migração dependem de aprovação do mapeamento antes de tocar saves reais. P08 pode exigir subetapas por chefe. O fluxo completo deve ser testável a cada incremento sem liberar features incompletas em produção.

## 4. Especificação por etapa

### P00 — Auditoria somente leitura (primeira autorização)
Ler GDD e documentos desta seção; inspecionar versão Godot, project.godot, árvore de cenas/scripts/recursos, autoloads, pipeline de morte/drop, runtime E11, Hero Lab, atributos/resolvers, ataques/skills, saves e IDs existentes, pacotes/contratos/moedas, árvore, UI, renderização, inputs, catálogo e assets. Distinguir funcionalidade comprovada no código, relatada, planejada e divergente. Não modificar código/assets/saves nem executar migração. Identificar caminho real do projeto, dependências, testes disponíveis, mudanças locais e baseline reproduzível (se não puder medir, registrar não medido). Entregar relatório com mapeamento arquivo/símbolo para cada sistema, inventário de IDs persistentes, exemplos de esquema de save anonimizados, proposta de migração/refund, riscos, decisões pendentes e próximos arquivos mínimos de P01. Sem acesso ao runtime, bloquear somente o item correspondente; não inferir implementação. Gate: desenvolvedor aprova auditoria e ordem ajustada.

### P01 — Fundação
[Enemy System](enemy-system-2.md), [Enemy Catalog](enemy-catalog.md), [Ashes](ashes-system.md), [Bestiary](bestiary-system.md), [Localization](localization.md), [Run Progression](run-progression.md). Catálogos configuráveis e IDs estáveis independentes de idioma; adaptadores de dados sem mudar ficha. Contexto Run vs Hero Lab/diagnóstico. Evento de morte lógica único, contadores/deltas de Bestiary e base de recompensa; commit de encerramento versionado, idempotente e transacional; backup/migração somente perfil de teste até aceite. Aplicar a política de persistência aprovada na seção 8; validar atomicidade/precedência de eventos antes de ativar em produção. Chaves estáveis, en fallback e pt-BR, sem strings de gameplay como IDs. Aceite: uma morte/um crédito, nenhum efeito colateral no Lab, save/recarga/teste de duplicação, não contar despawn, preservar saves, regressão E11. Não criar segunda economia.

### P02 — Resolver
[Mastery Tree](mastery-tree.md), [Hero Soul Mastery](hero-soul-mastery.md), [Hero Progression](hero-progression.md), [Hero Skills](hero-skills.html), [Basic Attacks](hero-basic-attacks.html), [Damage Area](damage-area-system.md). Refatorar apenas pontos necessários, referência → fixos → percentuais aditivos → escopos → clamps. Verificar conversões de atributos e caps legados, fontes únicas, frequência vs intervalo, Skill CDR independente, HP fracionário, dano/curas e condições. Sem alterar atributos base/efeitos legados sem aprovação; casos de equivalência e limites, valores de referência, recovery 0,5 s. Aceite: comparação de ataques/skills e 56 efeitos legados antes/depois, exemplos matemáticos da documentação, nenhuma duplicação, Lab e run usam mesmos resolvers. Se legacy incompatível, reportar antes de mudar.

### P03 — Fluxo de jornada e Director
[Run Progression](run-progression.md), [Enemy Catalog](enemy-catalog.md), [Boss System](boss-system.md). Estados preparação, Horde, Boss, reward, transição, pausa/choice/aim, terminal com relógios ativos separados e precedência de derrota. Implementar vertical slice Depth I antes de ampliar catálogo, usando atributos fixos e Threat Budget configurável; 240 s de hordas, pools, spawn externo, cessação no chefe, sobreviventes mantidos, sem dívida de spawns. Testar estado/relógio, pausa, derrota e transição contínua sem reset. Definir densidade/cap por medição, não assumir 500 como limite. Visual de biomas e Demon Lord não fechados; usar referências provisórias explicitamente, sem prometer conteúdo final.

### P04 — Contratos
[Soul Contracts](soul-contracts.md), [Sanctuary UX/UI](sanctuary-ux-ui.md). 5 moedas inicial, 2 Common, estoque 4/4/2 por desbloqueios, preços 3/5/7 e tier exato, sem raridade individual. Preparação automática uma vez, Batalhar explícito, reencarnação em nível 1, duplicatas, spawn válido. Cartas/baús usam mesmo recrutamento sem moedas. Aceite: saldo, estoques, sem renovação em troca de tela, compra repetida, reset normal ao fim, condições de zero heróis e limites de equipe (decidir antes de fixar cap). Migração de pacotes conforme P00/P09, não descartar reservas.

### P05 — Cinzas e Soul Bar
[Ashes](ashes-system.md), [Cards](roguelike-cards.md). 1 Ashes por comum, um objeto, absorção única, dupla contagem sem gasto permanente, reconciliação no término, 10/+10 limiar (primeiro provisório), sem números visíveis. Escolha 3 IDs distintos, confirmação, pausa total e fila/excedente. Começar com cartas representativas de cada fluxo (ofensiva, cura, passiva, contrato, recrutamento; sem eventos ainda). Mira segue cursor, clique válido, ESC/direito retorna à mesma oferta, sem reroll, drag bloqueado, relógios congelados, resolver instantâneo idempotente, efeitos persistentes só em tempo ativo. Aceite: overflow, múltiplas escolhas, clique duplicado, pausa de ataques/efeitos/spawns, encerramento sem novas cartas, nenhuma moeda duplicada. Calibrar densidade junto ao Director depois de integrar jornada.

### P06 — Heróis
[Hero Progression](hero-progression.md), [Hero Soul Mastery](hero-soul-mastery.md). 1 XP coletiva por comum, 10 por chefe, sem bônus de last hit/invocador, heróis vivos elegíveis, níveis 1–5, 15/40/75/120 cumulativos, bônus lineares HP/ATK +10%, MOVE +5%, intervalo −5% provisório por evolução, cura total, sem reset de skill. Aura leve; primeiro nível 5 desperta classe, persistir em derrota normal, sem XP retroativa, não dar Hero Souls por despertar. Hero Souls conforme baús/eventos, 5/10/15 por chefe. Aceite: classes suporte, duplicatas, novos recrutas, morte simultânea, caps, cura, aura, registro único e Lab isolado. Testar XP fracionária com fontes posteriores.

### P07 — 47 cartas não-evento
[Cards](roguelike-cards.md), [Damage Area](damage-area-system.md). Incrementos: seis ofensivas, seis suporte, 12 passivas herói, seis torre, 14 heróis, três contratos. Habilitar apenas efeitos testados, sem cards de evento antes P10. Peso por categoria e carta, contexto sem garantia, sem duplicatas por oferta, tier condicional por Depth; caps de passivas, buffs renovam, áreas independentes, XP fracionária, HP perdido preservado. Validação carta por carta no Lab e testes de distribuição curtos/representativos, sem benchmark extenso. Aceite: matriz dos 47 IDs/efeitos, valores de dados, UI mostra benefício/limite, nenhuma carta inelegível ou efeito fictício. Não reintroduzir status nos comuns.

### P08 — Chefes e jornada intermediária
[Boss System](boss-system.md), [Run Progression](run-progression.md), [Enemy Catalog](enemy-catalog.md). Subentregas: Lesser 3; Greater 3; Supreme 2; baús/HUD/transição e Depths I–V. Especificar parâmetros faltantes de skills/telegraph, alvos, tempos e reforços com desenvolvedor antes de implementar cada grupo; atributos fixos, 1/1/2/3 caveiras, sorteio sem repetição, sem hordas durante boss, exceções limitadas Nethrion/Thal’Zerath. Baús: 10 Ashes, 5/10/15 Souls, Common/Rare/Epic, XP chefe +10 antes do recruta; resolver carta pendente antes de nova etapa; reservar integração de descoberta P11. Sem cura/rez automática; Sanctuary Stone posterior. Sem hard timer de chefe. Aceite: cada boss testado isoladamente e em jornada; mortes e baús únicos, telegraph igual à área real, pausa/XP/contratos/fila, transições sem reset, nenhuma horda ordinária durante boss. Demon Lord não implementado antes de spec própria.

### P09 — Metaprogressão
[Mastery Tree](mastery-tree.md), [Hero Soul Mastery](hero-soul-mastery.md), [Sanctuary UX/UI](sanctuary-ux-ui.md). Subentregas: mapeamento/migração de saves, 42 compras globais (reservar 3 slots de relíquia até P11), 70 individuais (56 IDs legados + 14), UI e topologia. 9.905 Ashes e 553 Hero Souls como custos de referência. Preservar adquiridas e efeitos, refund auditado de chance incompatível, sem gates entre tiers, despertar para novas compras, cadeia I–V. Estado de nó oculto/revelado/sem saldo/comprado, confirmação, pan/zoom, não cruzar conexões nem atravessar nós mesmo ocultos; agrupamento visual sem mudar compras lógicas. Aceite: mapa de migração testado em cópia, compra atômica e efeito real de cada nó liberado, sem nós inertes, nenhum reset/duplicação, regressão de 56 existentes, validação geométrica. Não ativar saves reais sem aprovação do mapa.

### P10 — Eventos
[World Events](world-events.md), [Cards](roguelike-cards.md). Cursed Altar, Forgotten Treasure, Treasure Goblin, Abyssal Portal, um ativo, chance natural por Depth, janela 60–120 s, intervalo 30 s, bloqueio a partir de 180 s, sem eventos durante bosses. Usar Director para spawns finitos, estados, timers e recompensas únicas. 4 cartas habilitadas após validação de cada evento; 51 total. Aceite: sucesso/falha, cap e janela, baú mutuamente exclusivo, fuga sem morte, portal grupo completo, XP/Ashes, no relic, sem pausa extra, desempenho. Sem invasões/chefes secretos.

### P11 — Relíquias
[Relic System](relic-system.md). Descoberta somente Greater, primeira garantida, 40%, garantia após duas falhas, sem duplicatas, contador persistente; 20 efeitos compartilhados e snapshot loadout, 1→4 slots, desbloquear 3 nós reais P09. Testar cada efeito e sinergias, Phoenix intercepta morte, Sanctuary Stone torre viva, Ashen Lantern não muda saldo, Pact sem garantia, raio/duração efetivos. Aceite: perfil de teste, pity/coleção completa, save idempotente, descoberta em derrota normal, equipamento só pré-run, todos os slots funcionam, nenhuma descoberta no Lab. Não ativar recompensa de relíquia sem sistema real.

### P12 — Bestiário
[Bestiary](bestiary-system.md), [Enemy Catalog](enemy-catalog.md). Conectar contadores P01 ao Santuário, 30 comuns com marco configurável 5.000, 9 chefes contagem/descoberta sem passiva, 30 recompensas auto na próxima run, sem moeda, progresso mesmo em derrota, save único. Aceite: tipos/mortes/duplicação, marco por espécie, snapshot, resolver aditivo, UI descoberta/progresso, Lab isolado, benchmark comparável. Testar com perfil isolado próximo ao limiar, não grind real.

### P13 — Interface, localização e integração
[Sanctuary UX/UI](sanctuary-ux-ui.md), [UI demo](ui-demo/), [Localization](localization.md), [Display](display-rendering.md). Consolidar Santuário, loja, Mastery Tree, Heroes, Relics, Bestiary, preparação, HUD, cartas/mira, eventos, boss/baú, transição, pausa, resultados, Settings, onboarding contextual conforme design validado. Neutralidade, laranja, pixel art sem degradê, contadores corretos, 16:9 e Smooth fixo, não copiar valores de demo. 12 idiomas, fontes/glifos/fallback, layout expandido, pluralização, traduções revisadas; sem textos embutidos. Aceite: fluxos reais navegáveis, teclado/mouse, estados, escala, todas as chaves/locais, sem duplicar lógica ou reset por navegação.

### P14 — Finalização
Antes de implementar, fechar spec Demon Lord (fases, habilidades, recompensas, pós-vitória, cenário/arte) e critérios de vitória/derrota simultânea. Não ampliar catálogo. Integrar final Depth V, resultados e reconciliação terminal, sem nova carta após fim. Balancear parâmetros configuráveis com playtests: Ashes/min e custos, escolha 15–25 como referência não obrigação, XP, dificuldade inicial, densidade, duração boss, perdas, eventos, relíquias, Bestiary, combinações aditivas e economia. Testes de regressão funcional e desempenho E11 em condições comparáveis; meta 500 comuns simultâneos a 60 FPS não garantida, anotar hardware, frame time, média/baixos FPS, contagem e efeitos. Validação manual pelo desenvolvedor; release somente após aceite de funcionalidade, dados, UI/localização, estabilidade e saves; build/export quando autorizado. Se meta não atingida, investigar gargalo sem desfazer E11 ou sacrificar gameplay sem aprovação.

## 5. Decisões que bloqueiam apenas suas respectivas etapas
- P00/P01: runtime real, schema/IDs e política de abandono/crash aprovados conforme seção 8; atomicidade/backup e mapa de migração de raridades/pacotes e restituição ainda exigem validação e autorização de ativação.
- P02: conversões e caps legados, composição de efeitos específicos; não substituir silenciosamente.
- P03/P04: cap de entidades/equipe, densidade e curva de Threat Budget; não fixar valores não aprovados.
- P08: parâmetros de habilidades/telegraph, reforços, transições e assets de biomas.
- P09: geometria definitiva da árvore, dados legados e compra de slots com efeito real.
- P10: cadência/posições/spawns exatos de eventos, taxa real de sucesso.
- P11: calibrar drop/pity e efeitos, não adicionar raridade.
- P12: associação individual provisória e taxa de eliminações por espécie; não incluir passiva de boss.
- P13: layouts finais, assets, traduções/fontes, controles e resolução.
- P14: Demon Lord e pós-vitória, balanceamento final, QA e performance. Não tratar previsões como resultados.

## 6. Relatório padrão de entrega
Para cada subtarefa Codex: ID/objetivo, documentos lidos (versão/SHA), arquivos/símbolos alterados, comportamento anterior/novo, critérios de aceite e evidência de cada teste, comandos e resultados observados (não inventar), limitações/regressões, testes manuais sugeridos no Hero Lab/run, impacto em save/desempenho, rollback, próximos bloqueios, status. Apenas propor próxima subtarefa; não executar automaticamente. Não usar saves reais como dados de teste. Manter uma checklist de implementação no projeto runtime, sem alterar status de design.

## 7. Primeiro prompt — P00 (copiar para Codex)
> Execute somente P00 do Plano Operacional de Ashen Souls. Leia o Master GDD 0.28 e o plano em https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md, além dos documentos vinculados pertinentes. Faça auditoria somente leitura do projeto Godot local. Identifique versão, cenas/scripts/recursos/autoloads, E11 e Hero Lab, morte lógica/drop/XP, catálogo/IDs, combate e atributos, estados da run, economia/contratos, maestrias, saves/migrações, UI/localização e testes. Compare código real com as regras aprovadas; classifique implementado/testado/planejado/divergente com arquivo/símbolo como evidência. Identifique mudanças locais e preserve-as. Entregue inventário de IDs/esquema de save sem dados pessoais, riscos e mapeamento de migração/refund proposto, baseline reproduzível ou não medido, dependências e lista de arquivos mínimos para P01. Não altere arquivos do jogo, assets ou saves, não rode migração, não exporte/build, não reescreva E11, não implemente features. Se testes de leitura/diagnóstico forem úteis, apenas focados e não destrutivos. Não invente resultados. Termine com relatório e proposta de P01; aguarde aprovação antes de implementar.


## 8. Registro operacional — aceites e política de persistência

**12/12/2026 — Aprovação explícita do desenvolvedor.** P00, P01.1 e P01.2 aprovadas após leitura dos relatórios e, para P01.1/P01.2, playtests manuais sem anormalidades relatadas. P01.3 posteriormente aprovada no escopo de perfis descartáveis. P01.4 e P01 integralmente aprovadas pelo desenvolvedor; P02.1 posteriormente aprovada e P02.2 autorizada conforme registro abaixo.

| Etapa | Estado | Evidência |
|---|---|---|
| P00 | APROVADO | [Auditoria](relatorios/p00-auditoria-tecnica.md); aceite explícito |
| P01.1 | APROVADO | [Catálogo e contexto](relatorios/p01-1-catalogo-especies-contexto-sessao.md); playtest sem erros relatados |
| P01.2 | APROVADO | [Baixa lógica e deltas](relatorios/p01-2-evento-baixa-logica-deltas.md); playtest sem anormalidades relatadas |
| P01.3 | APROVADO | [Persistência transacional](relatorios/p01-3-persistencia-transacional-migracao-teste.md); validação em fixtures descartáveis e aceite do desenvolvedor; v4 não habilitado em produção |
| P01.4 | APROVADO | [Localização e validação integrada](relatorios/p01-4-localizacao-validacao-integrada.md); aceite do desenvolvedor |
| P01 | APROVADO | Fundação integrada; v4 continua exclusivamente experimental |
| P02.1 | APROVADO | [Auditoria e baseline](relatorios/p02-1-auditoria-atributos-baseline-equivalencia.md); 56 testes focados e duas capturas idênticas; aceite explícito |
| P02.2 | APROVADO | [Resolver e equivalência](relatorios/p02-2-attribute-resolver-equivalencia-legada.md); 140 casos, 6.127 verificações, nenhuma falha; aceite explícito |
| P02.3 | APROVADO | [Integração e validação](relatorios/p02-3-integracao-resolver-validacao.md); 56/56 focais, 4.432 campos equivalentes; aceite do desenvolvedor |
| P02 | APROVADO | Resolver integrado à Run e Hero Lab; desempenho integrado não medido |
| P03 | APROVADO | Jornada e Director no escopo isolado; integração de produção e calibração definitiva pendentes |
| P03.1 | APROVADO | [Slice e Director inicial](relatorios/p03-1-estrutura-jornada-director-inicial.md); teste de jornada e aceite explícito do desenvolvedor |
| P03.2 | APROVADO | [Catálogo e Director](relatorios/p03-2-catalogo-enemy-director.md); 30/30 fichas, cinco pools e estados; [B04 resolvido](relatorios/p03-investigacao-b04-seed-21.md); aceite explícito |
| P04 | APROVADO | [Soul Contracts](relatorios/p04-soul-contracts.md); suíte 25/25, playtest gráfico e aceite explícito no escopo isolado |
| P05 | APROVADO | [Ashes e Soul Bar](relatorios/p05-ashes-soul-bar.md); nove cartas e fluxo isolado validados; aceite explícito |
| P06 | APROVADO | [Hero Leveling e Awakening](relatorios/p06-hero-leveling-awakening.md); aceite explícito no escopo isolado; spritesheets pendentes |
| P07 | EM ANDAMENTO | P07.1 autorizada; P07.2 planejada |
| P07.1 | TESTADO TECNICAMENTE — AGUARDA ACEITE | 30/47 cartas; testes focados e gráfico passaram conforme resumo de entrega; composição provisória |
| P07.2 | PLANEJADO | 17 passivas restantes e composição de atributos, total 47/47 |
| P08–P14 | PLANEJADO | Dependências e gates deste plano |

A referência quebrada em enemy.tscn foi corrigida conforme confirmação do desenvolvedor e importação/abertura direta relatadas na P01.2. Teste de duração de efeito de morte passou com FPS fixo, após falha sem FPS fixo; fragilidade temporal permanece registrada. Crescimento do mapa de deduplicação em sessões longas e meta quantitativa de 500 comuns a 60 FPS ainda não medidos.

### Política de persistência aprovada

- Vitória e derrota normais consolidam progresso elegível uma única vez, automaticamente no encerramento lógico da partida, sem depender de interação com a tela de resultados.
- Abandono voluntário durante combate e crash/fechamento forçado antes do encerramento descartam progresso temporário da partida; preservar progresso permanente anterior e recuperar último perfil válido. Não alterar nesta fundação a lógica legada de reservas/loja sem necessidade ou aprovação.
- Fechamento após gravação terminal bem-sucedida preserva o progresso consolidado. Não implementar autosave periódico ou retomada de combate interrompido.
- Falha de gravação: preservar último save válido, manter transação pendente em memória enquanto possível e permitir retry sem duplicação. Não reportar sucesso antes da confirmação de gravação.
- Corrupção do save principal: tentar recuperar backup válido, sem reset silencioso. Recibo único de encerramento impede reaplicação de recompensas após retry, recarga ou reabertura dos resultados.
- Hero Lab e diagnóstico nunca concedem progresso permanente. Preservar precedência de derrota simultânea e reconciliação de recompensas legadas.
- P01.3 implementa e valida o contrato somente em perfis descartáveis/fixtures; ativação no perfil real, migração econômica, conversão para Ashes e restituições continuam dependentes de autorização própria e mapa auditado. Não conceder passivas do Bestiário antes da etapa autorizada.

Estas decisões substituem as menções anteriores a política de abandono/crash ainda pendente nos documentos de design; não alteram os demais requisitos, a sequência P00–P14 ou os gates de migração.

### Aceite P01.3 e condições remanescentes

P01.3 aprovada no escopo experimental: snapshot terminal v4, recibo por ciclo e nonce de tentativa, retry e recuperação, migração sintética v2/v3. O fluxo de produção continua v3. A aprovação não autoriza migração ou ativação em perfis reais. Fixture ampliada de 4.087 bytes (limite de 64 KiB); não representa limite máximo futuro. Antes de ativar em produção, revisar proteção contra múltiplos escritores, interrupção durante escrita e recuperação por backup anterior (possível perda do último commit), medir latência e autorizar o mapa de migração. Falhas físicas de armazenamento não foram testadas. P01.4 deve preservar o isolamento do v4, validar regressões integradas e estabelecer localização en/pt-BR com fallback en; tradução integral fica para P13. Meta de desempenho E11 permanece não comprovada.

### Aceite P01.4 / P01 e sequência P02

Fundação aprovada pelo desenvolvedor. Localização inicial en/pt-BR, fallback en, seleção persistida nas configurações e 67 mensagens por catálogo, com inspeção visual limitada às telas relatadas em 1280 × 720. A aprovação não significa tradução integral, ativação do v4 em produção ou validação quantitativa de desempenho. Novos textos visíveis devem seguir as convenções en/pt-BR estabelecidas na P01.4. Permanecem pendentes a medição de desempenho, a revisão de instruções obsoletas em AGENTS.md e os gates de persistência anteriores.

P02 será dividida em P02.1 (auditoria somente leitura do runtime e baseline reproduzível com fixtures de teste), P02.2 (implementação do resolver compartilhado com equivalência legada e regras de composição validadas), P02.3 (integração dos consumidores, regressões de run/Hero Lab e 56 maestrias). P02.1 concluída e aprovada; P02.2 autorizada exclusivamente no escopo isolado descrito abaixo, sem alteração de fórmulas, atributos, efeitos, economia ou dados de produção. Registrar divergências entre legado e especificações como decisões pendentes; não alterar silenciosamente balanceamento nem ativar funcionalidades futuras. Cada subtarefa exige relatório e aceite próprio.


### Aceite P02.1 e decisões autorizadas para P02.2

**12/12/2026 — Aprovação explícita do desenvolvedor.** P02.1 aprovada após análise do relatório, fichas e baseline estruturado. Os 56 testes focados passaram e duas capturas independentes coincidiram. Nenhuma fórmula ou ficha de produção alterada; validação gráfica e cadência prolongada ficam para integração. O baseline original não deve ser sobrescrito para acomodar diferenças.

- Preservar integralmente composição matemática legada, escopos, ordem de operações, precisão fracionária, efeitos das 56 maestrias individuais e raridades até substituição autorizada na P04. Um núcleo único com adaptador legado explícito; sem segundo combate. Resolver a partir de referências imutáveis, sem acumular modificadores por recálculo.
- Composição aditiva continua regra de design futura, testada isoladamente com entradas sintéticas. Normalização das fontes legadas e convivência matemática com novas fontes exigem decisão explícita antes de sua ativação. Sem rebalanceamento disfarçado de refatoração.
- Preservar caps legados e recovery de 0,5 s; limites futuros configuráveis em testes, não ativados. Preservar buffs, cura, escudos, invocações, snapshots de projéteis e áreas, coeficientes e timings aprovados; separar atributos de parâmetros de ação e operações econômicas.
- Autorizar alinhamento estritamente documental das instruções obsoletas de AGENTS.md sobre sprites estáticos e remoção visual imediata, somente nos trechos identificados e sob autoridade de edição do projeto; não alterar outras instruções ou comportamento.
- P02.2: implementar funções puras, adaptador legado, descritores separados de básico/skill, testes matemáticos e comparação automatizada com o JSON congelado. Nenhuma integração de consumidores de produção, alteração de fichas, economia, saves, efeitos ou caps. P02.3 depende de novo aceite e cobre integração Run/Hero Lab, testes funcionais dos 56 efeitos e playtest.
- Especificação vinculante da transição: [Mastery Tree, seção 8.1](mastery-tree.md#81-transição-do-resolver--decisão-aprovada-na-p021-12122026). Evidências: [relatório](relatorios/p02-1-auditoria-atributos-baseline-equivalencia.md), [fichas](relatorios/p02-1-fichas-maestrias-medidas.md) e [baseline](relatorios/p02-1-baseline-equivalencia.json).

A aprovação não habilita o v4 em produção, a remoção das raridades legadas, novas fontes de atributos, nem comprova a meta de desempenho E11. Permanecem os gates de persistência e balanceamento das etapas posteriores.


### Aceite P02.2 e autorização P02.3

P02.2 aprovada pelo desenvolvedor no escopo isolado. [Relatório](relatorios/p02-2-attribute-resolver-equivalencia-legada.md) e [matriz de equivalência](relatorios/p02-2-matriz-equivalencia.json): 140 casos, 6.127 verificações, nenhuma falha, erro absoluto máximo de 5,6843418860808e-14 e 76 hashes de insumos preservados. Os dois trechos obsoletos de AGENTS.md foram alinhados conforme autorização. A composição aditiva e os caps futuros permanecem exclusivamente sintéticos.

Autoriza-se P02.3: integrar incrementalmente o núcleo e adaptador existentes aos consumidores reais da Run e Hero Lab, preservando composição/caps legados, relógios, estados e snapshots. Comparação em sombra somente em diagnóstico temporário; ao concluir a equivalência, eliminar caminhos redundantes de produção sem perder rollback de código. Reutilizar baseline e testes existentes, confirmar os 56 efeitos individuais no caminho novo e validar regressões diretamente afetadas; playtest do desenvolvedor antes do aceite da P02. Não ativar fontes futuras, migrações ou rebalanceamento. Desempenho integrado e política híbrida de fontes futuras continuam pendentes.

**Economia de processamento:** consultar somente referências pertinentes, reutilizar evidências/fixtures, evitar auditorias repetidas e testes sem relação com a mudança. Relatórios concisos; regressões abrangentes apenas em gates que as justifiquem. Aplicam-se os limites de execução da seção 2. Não avançar para P03 sem aceite.

### Roadmap visual — atualização contínua

[Roadmap visual](roadmap/index.html) · https://codex-game-studio.vercel.app/ashen-souls/roadmap/

Manter o índice visual sincronizado com este Plano Operacional e os relatórios a cada mudança de etapa ou aceite. Atualizar os estados, subtarefas, evidências, pendências pertinentes e data no bloco de dados de `roadmap/index.html`, no mesmo ciclo de documentação. A página calcula os indicadores automaticamente a partir das etapas principais aprovadas (P00–P14); subtarefas não aumentam a contagem geral. Diferenciar autorização, implementação, validação e aceite. Não marcar uma etapa aprovada sem aceite explícito. Esta página não substitui o Plano Operacional nem mede esforço, tempo restante ou funcionalidades do runtime.


### P02.3 — Validação técnica (12/12/2026)

[Relatório de integração](relatorios/p02-3-integracao-resolver-validacao.md): Run e Hero Lab compartilham o resolver legado; 56/56 efeitos individuais coincidem com medidas funcionais P02.1, 4.432 campos coincidem com o baseline (erro absoluto máximo zero). Relógios, snapshots, recálculo sem cura/acúmulo e regressões focadas validados. Sem resolução em sombra em produção. Save v3 preservado, v4 apenas experimental, nenhum save real acessado nos testes. Playtest do desenvolvedor pendente; custo integrado e meta E11 não medidos. P02.3 e P02 não aprovadas até aceite explícito; P03 permanece planejada. A normalização aditiva e novos caps seguem fora do escopo.


### Aceite P02 e início da P03 — 13/12/2026

O desenvolvedor aprovou a P02.3 e a P02 integralmente e autorizou prosseguir. Fase A concluída; 3 de 15 etapas principais aprovadas. Não foram fornecidos números de desempenho nem evidências detalhadas de playtest adicional; a meta E11, o custo integrado do resolver, a normalização aditiva futura e os gates de migração permanecem pendentes. Não interpretar o aceite como autorização de novos caps, v4 real ou alterações de balanceamento.

P03 dividida em duas entregas para separar o fluxo da jornada da ampliação do catálogo:
- **P03.1 (autorizada):** máquina de estados e relógios, Director mínimo com perfis provisórios fixos já suportados, primeira Depth jogável em cenário de teste isolado na mesma ArenaCombat, chefe provisório, recompensa apenas como gate de fluxo e transição para início da Depth II sem reset. Preservar economia e runtime de produção enquanto o slice for parcial; sem vitória definitiva por chefe intermediário. Reutilizar infraestrutura de contexto/fixtures e exposição debug existente; não criar segundo combate ou modo permanente. Parâmetros de emissão/cap de teste explícitos e provisórios, sem dívida de spawn, sem assumir 500 como cap. Usar 240 s como duração padrão e relógio acelerado/fixtures para testes curtos.
- **P03.2 (planejada, sujeita ao aceite e refinamento após P03.1):** integrar fichas fixas do catálogo, pools das cinco Depths, ataque ranged comum de alvo único quando necessário, orçamento/pesos/pacing configuráveis e validação de densidade. Fechar o fluxo e a integração autorizada da P03, sem antecipar chefes finais, cartas, recompensas ou demais sistemas de etapas posteriores. Definir parâmetros e limites com evidência e aprovação, evitando uma auditoria ampla ou reconstrução do E11.

Aplicar Run Progression, Enemy Catalog e Boss System. Preservar resolver aprovado, E11/E08.1, P01, cristais e reservas até respectivas substituições. P03.1 não autoriza alterar fichas de produção, implementar novos chefes, importar biomas finais, ativar v4 ou antecipar P04+. Relatório focado e aceite obrigatório antes de P03.2.


### P03.1 — Validação técnica (13/12/2026)

[Relatório](relatorios/p03-1-estrutura-jornada-director-inicial.md): slice DIAGNOSTIC reutiliza ArenaCombat, E11/E08.1 e resolver; 240 s de horda, chefe único, confirmação sem prêmio e transição ativa de 10 s sem reset/cura. Seed 704 chegou à Depth II em 256,65 s, torre 20 HP (24 HP antes da transição). Teste de jornada e regressões focadas passaram. Pool bone_spider/branch_golem, emissão a cada 4 s, orçamento 1–3, máximo 2 por emissão e cap 18 são provisórios, não catálogo/balanceamento aprovados. Run de produção e Hero Lab mantêm fluxos anteriores. Sem evidência de FPS sustentado.

Suíte padrão bloqueada no cenário letal do Mage em tests/heroes.gd, relatado como preexistente; confirmar origem e corrigir de forma direcionada ou justificar a pendência antes do gate da P03.2, sem relaxar expectativas nem alterar gameplay para fazer o teste passar. Playtest do desenvolvedor e aceite P03.1 pendentes; P03.2 não autorizada.


### Aceite P03.1 e autorização P03.2

O desenvolvedor aprovou a P03.1 após acessar o playtest isolado. A captura mostra o HUD em PT-BR, Profundidade I/V, tempo de combate 00:34, horda restante 03:26 e controle Retomar. O aceite é explícito; a imagem por si só não comprova o fluxo completo de chefe/transição, cuja evidência técnica está no relatório anterior. A P03 permanece em andamento (3/15 etapas principais aprovadas).

P03.2 autorizada conforme Enemy Catalog, Run Progression e escopo anterior: fichas fixas das 30 espécies, incluindo ATK fracionário, 21 Melee e 9 Ranged de alvo único; pools e Threat Cost por espécie; emissão, pesos e limites configuráveis; calibrar inicialmente sem atribuir caráter definitivo ao cap 18 do slice nem à meta E11 de 500. Preservar E11/E08.1, IDs, recuperação, geometria de alcance e resolver. Concluir estrutura de jornada em contexto isolado, com chefes provisórios e gate de recompensa sem recursos novos; preservar fluxo de produção legado enquanto não houver integração funcional completa e aceite específico. Não simular vitória definitiva na ausência do Demon Lord nem antecipar P04–P14.

Investigar pontualmente a falha letal do Mage em tests/heroes.gd no início da entrega; confirmar causa, corrigir fixture se comprovadamente inadequada, ou registrar bloqueio real. Não alterar gameplay ou enfraquecer asserções apenas para obter aprovação. Validar catálogo e pools com testes de dados, trajetórias de ranged/ATK fracionário, cap/rotas e relógios; usar testes curtos representativos e playtest manual comparável para calibração/performance. Números de emissão, pesos, cap e projectile speed ainda não definidos são parâmetros provisórios explícitos, sujeitos a aceite. Sem benchmarks extensos, novas auditorias ou alterações de save. A P04 depende de aceite da P03.


### P03.2 — Validação técnica (13/12/2026)

[Relatório](relatorios/p03-2-catalogo-enemy-director.md): 30 fichas fixas, 21 melee e 9 ranged de alvo único com dano fracionário, pools das cinco profundidades, estados e transições testados no contexto DIAGNOSTIC; encerramento sem vitória definitiva. Fluxos do Santuário e Hero Lab e saves reais preservados. Mage corrigido na fixture sem mudar IA nem asserções. B04 permanece falhando: seed 21 termina em derrota aos 92,43 s, mesmo resultado anterior relatado. Confirmar pontualmente se expectativa da fixture está desatualizada ou há regressão funcional; não ajustar gameplay, selecionar seed conveniente, desabilitar teste ou relaxar asserções para obter sucesso. Parecer: validação técnica do slice satisfatória, aceite final sujeito ao diagnóstico B04 e playtest representativo do desenvolvedor.

Seed 704 em entradas diretas com Knight/Mage/Archer, torre 30 HP e sem reposicionamento: Depth I confirmação com 25,10 HP; III derrota durante chefe; V derrota na horda aos 94,15 s. Não inferir balanceamento final nem necessidade de reduzir dificuldade: progressão, cartas e recompensas futuras ainda ausentes. Caps provisórios 16–24, emissão 6,0–4,75 s, orçamento configurável; não são limites de produção. Meta de desempenho E11 e integração à batalha convencional continuam pendentes. P04 não autorizada.


### P03 — Encerramento da investigação B04 (13/12/2026)

[Relatório B04](relatorios/p03-investigacao-b04-seed-21.md): revisão histórica 1816ceb vencia automaticamente na seed 21 (99,68 s, torre 12 HP); runtime atual perde coerentemente aos 92,43 s após morte do Guardian isolado aos 55,43 s. Não foi isolada uma única mudança de runtime responsável por toda a diferença histórica. Corrigida exclusivamente a fixture tests/b04_playtest.gd: reposicionamento do Guardian aos 50 s pela ação normal ArenaCombat.try_reposition, com verificação de aceite. Seed, equipe, fichas e asserções preservadas; vitória aos 106,28 s com torre 17 HP. B04 headless e gráfico, reposicionamento e progressão passaram. Ciclo gráfico completo passou sem V-Sync após timeout com V-Sync ativo; não há comprovação de desempenho sustentado nem de nova execução integral da suíte padrão. O teste agora valida uma vitória com intervenção tática, não vitória automática. Pendência B04 resolvida no escopo da fixture; não alterar balanceamento nem solicitar nova auditoria. P03 permanece aguardando aceite explícito do desenvolvedor; P04 não autorizada. Integração à Run convencional, calibração definitiva e meta E11 permanecem pendentes.


### Aceite P03 e autorização P04 — 13/12/2026

P03.2 e P03 aprovadas expressamente pelo desenvolvedor no escopo de jornada/Director isolados (4/15 etapas principais). B04 e Mage resolvidos nas fixtures; nenhuma nova execução integral da suíte padrão ou medição de FPS foi comprovada. Não inferir autorização de integração ao perfil real, balanceamento definitivo ou vitória final. Preservar jornada e catálogo aprovados para os próximos incrementos.

Autoriza-se P04 em uma entrega funcional, em perfil descartável: loja, estoque, compra atômica e preparação automática de Soul Contracts com tier exato e sem bônus de raridade individual para novos contratos; utilizar o resolver e recrutamento compartilhados, ligar o fluxo à jornada isolada da P03 sem duplicar combate. Aplicar a especificação Soul Contracts e os direitos compatíveis de Reserves/Contracts já existentes, mantendo a economia legada de cristais, 56 efeitos individuais e IDs adquiridos. UI funcional EN/PT-BR; acabamento P13. Sorteio uniforme de classes dentro do tier como baseline provisório para loja, configurável e separado dos antigos bônus de chance. Não fixar cap de equipe nem nova regra de zero heróis sem decisão; verificar comportamento atual e explicitar limites provisórios necessários ao diagnóstico.

Reutilizar a auditoria P00 e o contrato P01 para testar preservação das reservas pagas, ordem, seed/estado RNG, resultados revelados e histórico em fixtures. Preservar dados e direitos legados; não rerrolar reservas, converter saldo, apagar compras de chance incompatíveis, inventar restituições ou ativar save v4. O destino de reservas antigas ainda não resolvidas e de bônus de raridade previamente adquiridos deve ser mapeado/proposto, não decidido implicitamente. Migração de perfil real e refund dependem de autorização e mapa aprovado, conforme P09. A produção permanece no v3 e no fluxo legado até autorização específica. Preparar uma entrada de recrutamento reutilizável por cartas e baús, sem implementar esses sistemas, XP ou despertar. Reutilizar testes focados de sessão, Santuário, resolver e persistência; não repetir auditorias ou a suíte de maestrias sem necessidade. Relatório conciso e aceite antes de P05.


### P04 — Validação técnica (13/12/2026)

[Relatório P04](relatorios/p04-soul-contracts.md): contratos 3/5/7 de tier exato e sem bônus individual, estoque 2 Common inicial e 4/4/2 máximo, Reserves até 20, compra e preparação automáticas com início explícito, duplicatas independentes e jornada P03 compartilhada. SoulRecruitment oferece entrada sem cobrança para futuros produtores. Esquema descartável p04-contracts-1, separado dos saves v2/v3, preserva RNG, reservas e resultados na retomada; gravação candidata e backup validados. GODOT_SOUL_CONTRACTS_OK (240 sorteios, 14 classes), GODOT_P04_VISUAL_OK em PT-BR e suíte padrão 25/25 passaram; resolver, localização e persistência experimental também passaram em testes focados. Produção e saves reais preservados.

Parecer técnico satisfatório, sem correção adicional recomendada. Capacidade de cinco unidades observada no diagnóstico não é cap aprovado; zero heróis mantém regra legada neste contexto. Reservas legadas sem resultado, direitos de raridade e restituição de bônus de chance continuam pendentes de decisão/mapeamento na P09. Backup anterior pode não recuperar a preparação mais recente se o principal for destruído; instância única por raiz descartável, resolver recuperação e concorrência antes de ativação real. P04 aguarda aceite explícito; P05 não autorizada. Desempenho E11, calibração definitiva e integração de produção seguem pendentes.


### Aceite P04 e autorização P05 — 13/12/2026

P04 aprovada expressamente pelo desenvolvedor em perfil isolado (5/15 etapas principais). Suíte padrão 25/25 e playtest gráfico relatados. Preservar os resultados de P04; migração real, reservas legadas sem resultado, direitos de raridade, restituições, concorrência e recuperação da última preparação continuam pendentes. Não presumir playtest manual adicional nem autorização de integração de produção.

P05 autorizada em uma entrega funcional, ampliando o fluxo isolado da P04/P03. Reutilizar coleta e baixa lógica existentes; 1 Ashes por comum, absorção única, crédito temporário da Soul Bar e contabilidade da run separada do saldo persistente descartável. Reconciliar drops no término normal elegível sem abrir cartas; preservar política de abandono/crash e encerramento idempotente da P01. Nenhuma conversão de cristais, save real, v4 de produção, nova Mastery Tree ou baú definitivo. O encerramento provisório da Depth V não equivale à vitória definitiva.

Aplicar Ashes & Hero Souls e Soul Bar/Roguelike Cards; limiar inicial configurável 10, +10 por escolha concluída, excedente preservado e ofertas estáveis de três IDs distintos, pausa de simulação, mira cancelável sem reroll e resolução única. Implementar somente cartas representativas: Meteor Shower, Inferno, Divine Healing, Tower Restoration, Sacred Repairs, Reincarnate Knight e os três Soul Contracts. Seleção operacional de nove cartas para cobrir impacto, área persistente, cura com/sem mira, passiva de regeneração com stack/cap e recrutamento, mantendo pelo menos três opções elegíveis mesmo sem heróis e com recrutamento bloqueado. Pesos/elegibilidade por especificação, renormalizados ao subconjunto; não simular distribuição final. Sacred Repairs usa regeneração de 0,5% do HP máximo/s por aquisição, cap 2, apenas tempo ativo, sem nova composição híbrida de atributos. Normalização legada/aditiva continua pendente antes de novas fontes que incidam sobre os mesmos atributos. Não ativar caps futuros. Reutilizar SoulRecruitment e áreas compartilhadas, respeitar a diferença de pulsos de cartas (sem impacto em t=0). Testes focados de coleta, fila, mira, pausa, resolução, persistência descartável e regressão da jornada/recrutamento. Não calibrar definitivamente a densidade nem perseguir meta de escolhas nesta entrega. P06 depende de aceite P05; P07/P10 completam catálogo.


### P05 — Validação técnica (13/12/2026)

[Relatório P05](relatorios/p05-ashes-soul-bar.md): launcher P04 reutilizado, nove cartas representativas funcionais, 1 Ashes por comum, coleta com atraso de 1 s, contabilidade da run separada da Soul Bar e do saldo descartável. Limiar 10/+10 configurável, três IDs distintos, pesos renormalizados, excedente, pausa integral, mira e cancelamento sem reroll. Sacred Repairs com cap 2; Inferno com seis pulsos ativos sem impacto t=0. Recrutamento usa SoulRecruitment e busca provisória de posições; três opções elegíveis mesmo sem heróis e sem spawn válido. Crédito terminal e renovação do ciclo na mesma transação; reconciliação de drops sem novas cartas, abandono/interrupção sem crédito e reservas preservadas. Produção e saves reais intactos.

GODOT_SOUL_CHOICES_OK, GODOT_P05_VISUAL_OK (PT-BR, barra alimentada por fixture), smoke e regressões focadas de coleta, jornada, contratos, progressão, reposicionamento, skills e persistência passaram. Em combate acelerado separado, seed 704 abriu primeira oferta na décima Ashes aos 75,53 s simulados. Não houve nova suíte ampla nem medição sustentada de FPS. Parecer técnico favorável; pesos, cadência e busca de posições provisórios, sem inferir balanceamento final ou cap de equipe. P05 aguarda aceite explícito; P06 não autorizada. Composição de novas fontes de atributos deve ser definida antes da P06, preservando efeitos legados e sem ativar caps futuros implicitamente.


### Aceite P05 e autorização P06 — 13/12/2026

P05 aprovada expressamente pelo desenvolvedor em perfil isolado (6/15 etapas principais). Testes focados e gráficos relatados; sem presumir nova suíte ampla ou playtest manual adicional. Preservar contabilidade, pausa, mira, cartas e contratos aprovados. P06 autorizada em uma entrega funcional conforme Hero Progression: XP coletiva por morte lógica (+1 comum/+10 chefe, inclusive provisório para teste), níveis 1–5, limiares acumulados 15/40/75/120, cura integral por evolução sem reset de relógios, nível máximo/aura e despertar único por classe. Reutilizar evento P01, resolver P02 e recrutamento P04/P05. Preservar prioridade de derrota simultânea, instâncias independentes, XP fracionária, nenhuma XP retroativa ou extra por golpe final/invocação. Persistir deltas de despertar no terminal normal elegível do perfil descartável, inclusive derrota e após morte posterior do herói; abandono/crash anterior ao terminal descarta deltas conforme política P01. Não conceder Hero Souls pelo despertar nem antecipar baús, melhorias individuais, cartas de XP ou relíquias.

**Proposta operacional de compatibilidade para o diagnóstico P06 (não é normalização definitiva nem autorização de rebalanceamento):** conservar o resultado legado permanente sem nível como referência imutável da instância, já sem raridade para contratos novos. Aplicar uma única contribuição de nível linear no resolver (HP/ATK ×[1+0,10×(nível−1)], MOVE ×[1+0,05×(nível−1)], intervalo básico ×[1−0,05×(nível−1)]), antes dos efeitos temporários legados, sem multiplicar novamente o resultado já modificado por nível. Preservar a matemática e snapshots legados, sem somar nível também como frequência, sem alterar Skill CDR, recovery, alcance ou caps. Nível 1 deve equivaler exatamente à referência P04. Validar equivalência e composição representativa com maestrias, Blessing e Anthem antes de ligar os bônus ao combate. Se a proposta conflitar com escopos reais ou exigir mudar efeitos legados, registrar a divergência e solicitar decisão antes de integrar esse ponto. Aprovação desta referência provisória para o slice fica sujeita ao aceite do prompt e da entrega; normalização aditiva entre novas fontes e legadas segue gate explícito antes de P07/P09 e da ativação real. Não generalizar a fórmula provisória como contrato de produção.

HUD funcional EN/PT-BR, nível/tooltip, feedback sem pausa, aura leve e notificação de despertar; consultar Hero Progression Visual Effects e usar assets oficiais se disponíveis no runtime. Os binários não estão confirmados no runtime; não inventar caminhos, recriar arte nem bloquear lógica por ausência de PNG, registrar fallback provisório. Hero Lab/diagnóstico de níveis usa mesmo resolver e lógica, sem progresso real. Preservar fluxo legado, saves e maestrias existentes. Testes focados (reutilizar fixtures, 30 s por execução quando aplicável), relatório e aceite antes de P07.


### P06 — Validação técnica (13/12/2026)

[Relatório P06](relatorios/p06-hero-leveling-awakening.md): XP coletiva por baixa lógica (+1 comum/+10 chefe), instâncias independentes, XP fracionária, níveis 1–5, cura integral sem reset de relógios. Despertar único por classe, delta persistido atomicamente com Cinzas/ciclo no terminal normal elegível, inclusive derrota e morte posterior; abandono/interrupção descarta deltas. Hero Lab usa lógica/resolver compartilhados sem crédito permanente. Nível 1 exatamente equivalente à P04; nível aplicado linearmente à referência permanente resolvida antes dos buffs legados. Anthem mantém frequência básica independente da Skill CDR; Assassin com intervalo permanente 1,239669 s, nível 5 e Anthem 25% resulta em 0,793388 s nominal. Composição provisória, sem ativação de novos caps ou normalização definitiva.

GODOT_HERO_PROGRESSION_OK e GODOT_P06_VISUAL_OK passaram, incluindo simultaneidade torre/chefe, cura, relógios, duplicatas, recarga, derrota e abandono. Verificação gráfica acelerou XP por fixture, não demonstra pacing natural. Smoke e regressões focadas passaram; nenhuma suíte ampla ou FPS sustentado medido. Quatro spritesheets oficiais não encontrados no runtime; anéis/pulsos provisórios, integração artística, pivôs e timings pendentes. Produção e saves reais preservados. Parecer técnico favorável no escopo isolado. P06 aguarda aceite explícito; P07 não autorizada. Antes de implementar passivas de atributos da P07, definir composição aditiva de fontes novas e compatibilidade com legadas, incluindo política de HP perdido, frequência, Skill CDR e caps; não promover fórmula provisória a regra definitiva implicitamente.


### Aceite P06 e autorização P07.1 — 13/12/2026

P06 aprovada expressamente pelo desenvolvedor no escopo isolado (7/15 etapas principais). XP, evolução, cura, relógios e despertar transacional validados; preservar a composição provisória do nível até o gate de normalização. Integração dos quatro spritesheets oficiais, pacing natural, desempenho e produção permanecem pendentes.

P07 dividida em duas entregas pelo risco de composição:
- **P07.1 (autorizada):** completar as seis cartas ofensivas, seis de suporte e 14 de recrutamento específico, preservando as três Soul Contracts e Sacred Repairs já implementadas. São 21 novas cartas: Thunderstrike, Divine Judgment, Abyssal Rift, Arrow Rain, Sacred Ground, Battle Fury, Guardian's Blessing, Arcane Renewal e as 13 cartas de classe além de Reincarnate Knight; total 30/47 habilitadas. Usar catálogo, pesos e geometria documentados, renormalizar ao subconjunto habilitado. Reutilizar SoulChoices, SoulRecruitment, HeroProgression, áreas e resolver; não antecipar eventos, relíquias, compras de novas maestrias ou as outras passivas.
- **P07.2 (planejada, não autorizada):** definir composição aditiva de fontes novas e compatibilidade com legadas, escopos, invocações, HP perdido, frequências e caps antes das 17 passivas restantes (12 herói e cinco torre). Completar matriz de 47 efeitos/IDs e distribuição; não ativar mudança matemática ampla implicitamente.

Para P07.1, proposta operacional restrita a buffs de suporte no diagnóstico: Battle Fury e Blessing devem somar seus percentuais de ATK sobre a mesma referência ajustada de nível da P06; Battle Fury e Anthem devem somar bônus de frequência no relógio básico, sem somar o nível novamente como frequência (redução direta do intervalo já aplicada). Sem Battle Fury, equivalência P06 exata; recast idêntico renova duração, não soma; expiração restaura contribuições corretas. Exemplo com Blessing 15% e Battle Fury 30%: ATK de referência P06 ×1,45; Anthem 25% e Battle Fury 20%: intervalo P06 sem buff /1,45. Não normalizar fontes permanentes legadas nesta entrega. Guardian's Blessing aplica redução de 40% uma vez por hit, preservando ordem e escopos existentes de escudos e stagger; não ativar caps globais futuros nem reinterpretar stagger como redução genérica. Confirmar composição com runtime antes de integrar; se houver conflito, reportar e aguardar decisão pontual. Arcane Renewal completa carga da skill sem disparo forçado durante pausa/recovery. Sacred Ground pulsa cura nos heróis vivos presentes em t=1…8 s ativos. Não importar cap 8 de skills para cartas de área; medir casos representativos e reportar risco, sem benchmark amplo. Proposta provisória para playtest, sujeita ao aceite, sem mudar produção.

Validar 30 IDs e efeitos, incluindo nove existentes por regressão direcionada; cobertura das 21 novas, pausa, sobreposição, buffs, alvos, recrutamento nível 1 sem XP retroativa, contexto/pesos e isolamento. Interface funcional EN/PT-BR, nomes, ícones oficiais se presentes, efeitos efetivos, raio/duração, sem redesign. Hero Lab/diagnóstico compartilha execução real das cartas. Usar testes curtos e fixtures existentes; relatório e gate de aceite antes de P07.2.


### P07.1 — Validação técnica (13/12/2026)

Registro baseado no resumo de entrega do Codex fornecido pelo desenvolvedor, sem relatório formal adicional. Playtest isolado com 30 cartas EN/PT-BR, incluindo 21 novas. Áreas persistentes pulsam após o primeiro segundo ativo, reavaliam alvos a cada pulso e se sobrepõem independentemente. Recrutas nível 1, XP zero, sem cobrança. Testes focados relatados como aprovados para os 30 IDs, pesos/elegibilidade, efeitos, escudos, cadências e compatibilidade P06; teste gráfico confirma pausa, mira e cancelamento sem novo sorteio. Composição Battle Fury/Blessing/Anthem restrita ao playtest. Diagnóstico: Hero Lab → Cartas → selecionar carta → Testar carta selecionada, sem progresso permanente. Não há evidência de suíte ampla, benchmark sustentado ou integração de produção nesta entrega. Parecer técnico favorável com base no resumo; aguarda aceite explícito da P07.1. P07.2 permanece planejada, com gate de composição e 17 passivas restantes.

**Política de entrega a partir da P07.1:** por decisão do desenvolvedor, o Codex prioriza implementação e validação, com resumo no chat de até 150 palavras (alterações, testes/resultados, pendências e playtest quando necessário). Não exige relatório formal, releituras, testes adicionais para documentação nem publicação de documentação pelo Codex. O acompanhamento externo registra evidências já obtidas no Plano Operacional e roadmap. Relatórios detalhados somente quando necessários em gates críticos, sem repetir auditorias. A redução efetiva de consumo ainda não foi medida.

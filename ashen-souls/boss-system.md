# Ashen Souls — Boss System 1.0 · Chefes e recompensas

**12/12/2026 — Direção e conceitos aprovados pelo desenvolvedor; implementação, parâmetros e balanceamento pendentes.** Complementa [Master GDD 0.26](index.html), [Run Progression](run-progression.md), [Enemy Catalog](enemy-catalog.md), [Ashes & Hero Souls](ashes-system.md). Não presumir que as habilidades descritas já existem no runtime.

**Assets visuais:** [especificação, inventário e dependências técnicas](resources-rewards-visual-assets.md).

## 1. Classificação e progressão

| Caveiras | Categoria | Pool aprovado | Depth | Meta inicial de duração |
|---:|---|---|---|---|
| 1 | Lesser Boss | Varkhan, Ghorvak, Morghast | I e II | 30–60 s |
| 2 | Greater Boss | Zyrax, Dolmorr, Nethrion | III | 45–90 s |
| 3 | Supreme Boss | Aureth, Thal’Zerath | IV | 60–120 s |
| Especial | Demon Lord | Confronto final garantido | V | 120–180 s |

Duração é referência de playtest, não cronômetro de derrota, HP dinâmico ou garantia. As metas somadas resultam em 4 min 45 s a 8 min 30 s de confrontos, antes de transições, além dos 20 min de hordas. Jogadores evoluídos podem matar chefes rapidamente. Seleção aleatória por dificuldade, sem repetição de chefe regular na mesma run: 3 × 2 × 3 × 2 = 36 sequências de chefes regulares, Demon Lord fixo. Pesos ainda a calibrar. Atributos fixos por chefe, inclusive quando elegível em I/II; preservar os números do catálogo como baseline não validado. Nenhuma escala automática por profundidade, tempo ou poder do jogador. Testar os três Lesser Bosses como primeiro confronto.

## 2. Habilidades exclusivas aprovadas como conceitos
Todo chefe regular tem ataque básico e habilidade(s) especial(is) característica(s): uma nos Lesser, duas nos Greater, duas ou três nos Supreme (três propostas para os dois atuais). Demon Lord terá exatamente duas habilidades especiais de área, conforme direção revisada em P14.1. Dano, área, cooldown, duração, alcance, animações, seleção de alvos, regras de torre, limites de invocação e demais parâmetros serão definidos posteriormente. Não reaproveitar as habilidades dos heróis como se fossem regras de boss.

### Varkhan, the Crimson Executioner — 1 caveira
- Crimson Cleave — Corte Carmesim: ataque horizontal frontal de grande alcance; área demarcada antes do golpe.

Desafio principal: Posicionamento.

### Ghorvak, the Bone Devourer — 1 caveira
- Ravenous Charge — Investida Voraz: investida em direção ao alvo, causando dano aos heróis no trajeto.

Desafio principal: Mobilidade.

### Morghast, the Profane Root — 1 caveira
- Profane Roots — Raízes Profanas: raízes emergem em regiões demarcadas, causando dano aos heróis atingidos.

Desafio principal: Controle de espaço.

### Zyrax, the Abyssal Stinger — 2 caveiras
- Abyssal Sting: perfuração frontal de grande alcance.
- Venom Pool: área persistente de dano periódico aos heróis.

Desafio principal: Movimentação e áreas perigosas.

### Dolmorr, the Herald of the Final Bell — 2 caveiras
- Funeral Bell: onda circular de dano.
- Final Toll: múltiplas regiões demarcadas explodem após aviso.

Desafio principal: Sobrevivência coletiva.

### Nethrion, the Soul Warden — 2 caveiras
- Soul Chains: ataque direcionado contra um grupo de heróis.
- Prison of the Damned: invoca grupo limitado de inimigos.

Desafio principal: Divisão de atenção.

### Aureth, the Fallen Saint — 3 caveiras
- Fallen Judgment: grande ataque frontal.
- Sacred Rupture: explosões sucessivas na arena.
- Broken Halo: onda de energia ao redor do chefe.

Desafio principal: Ataques sucessivos e posicionamento.

### Thal’Zerath, the Profane Inquisitor — 3 caveiras
- Profane Flames: regiões persistentes de fogo.
- Inquisition: ataque direcionado contra herói prioritário.
- Forbidden Ritual: invoca reforços demoníacos limitados.

Desafio principal: Controle de arena e ameaças simultâneas.

## 3. Confronto e avisos
Ao completar 240 s de Horde Phase, aviso visual/sonoro e spawn fora da área visível; Enemy Director cessa spawns ordinários ao surgir o chefe, sem dívida de spawns. Inimigos já vivos permanecem. Apenas mecânicas explícitas do chefe permitem reforços próprios, limitados para impedir farming infinito (Nethrion e Thal’Zerath). Chefes mantêm runtime próprio; preservar comportamento atual até integração validada. Heróis, torre, reposicionamento, XP, cartas e Soul Bar continuam funcionais. Chefe pode atacar heróis ou torre conforme especificação individual. Sem tempo limite rígido.

Ataques especiais seguem preparação → telegraph visual → execução/efeito → recuperação. Demarcar a geometria real da área perigosa (cone, círculo, trajeto etc.) antes do dano; aviso legível entre hordas e efeitos. A direção de design revisada pelo desenvolvedor em 14/12/2026 prioriza estratégia de composição, progressão, cura e resistência: não balancear chefes supondo que o jogador esquive de seus ataques. Telegraphs comunicam o dano e a geometria, não impõem obrigação de reação manual. Reposicionamento existente permanece disponível, com ênfase nas hordas. A revisão não autoriza reimplementar os oito chefes regulares aprovados; avaliar somente lacunas materiais no balanceamento integrado. Dano em áreas persistentes sobre heróis não exige reintroduzir status negativos nos inimigos comuns.

## 4. HUD
Aviso de chegada; nome do chefe e barra global de HP no HUD; 1–3 caveiras sobre o sprite dos chefes regulares. Contagem regressiva substituída por Boss Encounter durante o confronto; apresentar Boss Defeated após morte. Demon Lord recebe apresentação singular; iconografia final em aberto. HUD não deve ocultar a arena.

## 5. Recompensas e transição
| Chefe | Contrato garantido (1) | Hero Souls | Ashes | Relíquia |
|---|---|---|---|---|
| 1 caveira | Common | 5 | 10 | Não |
| 2 caveiras | Rare | 10 | 10 | Possível |
| 3 caveiras | Epic | 15 | 10 | Não |

Demon Lord: recompensa terminal especial de 20 Ashes e 25 Hero Souls, sem contrato e sem relíquia, conforme P14.1 aprovada. Relíquias exclusivamente de baús de duas caveiras; não equipar automaticamente durante a run. Quantidades acima aprovadas como baseline configurável para playtest; descoberta de relíquia aprovada em [Relic System 1.0](relic-system.md): primeira garantida, 40% base, garantia após duas falhas elegíveis consecutivas, sem duplicatas. Recompensa final definida em P14.1. Quatro baús intermediários: 40 Ashes, 35 Hero Souls, quatro contratos.

Fluxo intermediário: morte lógica única e +10 XP coletiva para cada herói vivo (antes do baú; sem bônus por golpe final ou crédito de comum) → Boss Defeated → interface de baú e recompensa com Continue (simulação pausada) → confirmar uma única vez, utilizar automaticamente 1 contrato sem moeda (herói nível 1, XP 0, sem XP retroativa do chefe), contabilizar Hero Souls e Ashes; 10 Ashes alimentam também Soul Bar, registrar relíquia permanente e contador de proteção uma única vez se elegível, conforme resultado fixo do baú → resolver escolhas de cartas pendentes sequencialmente, inclusive mira → transição visual e breve respiro → nova fase de hordas. Não iniciar relógio de transição enquanto houver confirmação/cartas pendentes. Não abrir contrato manualmente nem curar/ressuscitar automaticamente os demais heróis. Sanctuary Stone, quando equipada, é exceção de cura da torre viva (15% do HP máximo na morte lógica do chefe); não alterar prioridade de derrota simultânea. Valores de exemplos de UI não constituem balanceamento. Vitória final encerra a run, sem abrir cartas ou iniciar nova profundidade. Prioridade de derrota simultânea, persistência em abandono/crash e entrega terminal devem respeitar o contrato de encerramento; não conceder contrato final conforme P14.1.

## 6. Critérios de aceite futuros
Seleção elegível sem repetição, atributos fixos, spawns regulares cessados, reforços limitados e exclusivos, avisos correspondentes ao hit real, pausa e relógios corretos, resolução de recompensa e escolhas sem duplicação, contrato do tier certo, relíquia somente 2 caveiras, ausência de cartas após encerramento, transição sem reset, derrota durante confronto e vitória final. Testar cada chefe no Hero Lab e em runs com diferentes composições e progressão, sem afetar save no laboratório. Medir duração, DPS, dano à torre, perdas, possibilidade de reação e desempenho. Habilidades secretas, invasões e pós-vitória fora do escopo atual.


## 7. P08.1 — Baseline operacional proposto para Lesser Bosses (13/12/2026)

**Proposta para aceite pelo desenvolvedor ao enviar o prompt da P08.1.** Não é balanceamento validado nem alteração de atributos básicos do Enemy Catalog. Valores configuráveis; priorizar oportunidades de resposta por reposicionamento e evitar dano inevitável excessivo.

| Chefe / habilidade | Dano por herói atingido | Geometria | Aviso | Execução | Recovery | Cooldown após recovery |
|---|---:|---|---:|---|---:|---:|
| Varkhan / Crimson Cleave | 2 | Retângulo frontal de 100 px de comprimento × 80 px de largura | 1,5 s | Impacto único | 0,75 s | 9 s |
| Ghorvak / Ravenous Charge | 2 | Trajeto frontal de até 120 px, faixa de 40 px de largura | 1,8 s | Investida a 160 px/s, no máximo 0,75 s | 0,75 s | 10 s |
| Morghast / Profane Roots | 2 | Até 2 círculos fixos de raio 36 px, centrados nos alvos | 2 s | Impacto único simultâneo | 0,75 s | 10 s |

Regras propostas comuns: ataques básicos mantêm ficha fixa e política de alvo vigente; specials visam heróis recrutados vivos, não a torre, sem fogo amigo ou efeitos negativos. Invocações mantêm interação de alvo/dano aliado existente quando elegíveis, sem XP extra. Seleção determinística do herói vivo mais próximo no começo do aviso, desempate por ID estável; Varkhan fixa origem e direção, Ghorvak fixa direção e distância válida (limitar por borda/obstáculo físico, incluindo torre), Morghast escolhe até dois heróis distintos por proximidade e fixa suas posições. Sem herói elegível, não iniciar especial; manter básicos contra alvos válidos. Aviso não persegue alvo depois de fixado. Geometria visual igual à área real, respeitar a convenção de colisão vigente e a trajetória efetiva; Ghorvak não atravessa torre/bordas, dano no percurso por varredura determinística, uma vez por alvo por cast; não extrapolar a faixa. Morghast aplica no máximo um hit por alvo por cast mesmo na interseção de círculos. Não adicionar knockback, slow, root, stun, veneno ou invocações aos Lesser.

Relógio de especial começa com cooldown completo no spawn e rearma após recovery; durante aviso/execução/recovery não iniciar básico simultâneo nem perseguir alvo, salvo deslocamento da própria investida. Não acumular rajadas de básicos represados. Toda a sequência congela em pausa/mira/cartas; morte ou encerramento cancela o cast ainda não resolvido. Sem dano de especial à torre nesta proposta; básicos mantêm alvo torre/herói conforme IA vigente. Aviso de chegada inicial de 2 s ativos sem congelar combate; cessar emissão ordinária aos 240 s na entrada do aviso, sem dívida, tentar spawn válido até sucesso preservando sobreviventes. Selecionar uniformemente entre Lesser elegíveis não derrotados/selecionados na mesma run, fixar resultado ao entrar na fase (sem rerrolar em retry de rota); usar IDs do catálogo. Metas de duração 30–60 s permanecem referências, não limites. Validar cada habilidade, reação, dano e integração no diagnóstico; ajustar apenas mediante evidência/aceite. Greater/Supreme e seus parâmetros seguem nos gates próprios. Baús definitivos e integração das quatro recompensas na P08.4.


## 8. P08.2 — Baseline operacional proposto para Greater Bosses (13/12/2026)

P08.1 aprovada pelo desenvolvedor conforme resumo de validação. P08.2 autorizada no escopo; parâmetros abaixo constituem proposta configurável para aceite ao enviar o prompt, não balanceamento validado. Preservar fichas básicas fixas de Zyrax (50 HP, 2,2 ATK, MOVE 48, intervalo 1,4 s), Dolmorr (64, 2,6, 30, 1,7 s) e Nethrion (76, 2,8, 34, 1,55 s), alcance melee 48 px conforme Enemy Catalog.

| Chefe / habilidade | Dano por alvo | Geometria | Aviso | Execução | Recovery | Cooldown após recovery |
|---|---:|---|---:|---|---:|---:|
| Zyrax / Abyssal Sting | 3 | Retângulo frontal 130 × 36 px | 1,5 s | Impacto único, sem deslocamento do chefe | 0,75 s | 9 s |
| Zyrax / Venom Pool | 1 por pulso | Círculo fixo raio 45 px | 1,8 s | 5 s, 5 pulsos a cada 1 s ativo, sem hit em t=0 | 0,75 s | 14 s |
| Dolmorr / Funeral Bell | 2,5 | Círculo de raio 90 px centrado no chefe | 2 s | Impacto único em todo o círculo, onda visual | 0,75 s | 10 s |
| Dolmorr / Final Toll | 3 | Até 3 círculos fixos de raio 36 px | 2,2 s | Impacto único simultâneo; um hit por alvo por cast | 0,75 s | 14 s |
| Nethrion / Soul Chains | 2,5 | Círculo fixo de raio 55 px centrado em grupo de heróis | 1,8 s | Impacto único | 0,75 s | 10 s |
| Nethrion / Prison of the Damned | — | Até 2 marcadores válidos próximos ao chefe, anel de 48–96 px | 2 s | Spawn de até 2 comuns, sem dano de impacto | 0,75 s | 16 s |

**Regras compartilhadas:** reutilizar executor P08.1 e política de alvo/dano aliado, sem ataque especial direto à torre, sem status negativos, knockback ou imobilização. Básicos mantêm ficha, alvo e cadência legados. Dois cooldowns de especial independentes, inicializados completos no spawn e rearmados após o recovery da própria habilidade; avançam apenas em simulação ativa, inclusive durante cast de outra skill. Uma única sequência de cast por chefe; não iniciar básico ou perseguir durante preparação/execução/recovery (Venom Pool permanece como área independente após criação). Após recovery, respeitar intervalo mínimo de 2 s ativos antes de iniciar outro especial; básicos podem funcionar nesse intervalo. Entre especiais elegíveis, escolher o que está pronto há mais tempo, desempate por ordem da tabela, sem acumular casts atrasados. Pausa, cartas e mira congelam relógios, áreas e avisos. Morte/encerramento cancela casts pendentes e remove áreas ofensivas próprias do chefe, sem hits tardios; não alterar política de áreas dos heróis/cartas. Geometria do telegraph e consulta de hit coincidentes, limites físicos e desempate por IDs estáveis.

**Alvos:** Abyssal Sting fixa origem/direção para o herói recrutado vivo mais próximo; Venom Pool fixa posição desse herói no início do aviso, consulta presença a cada pulso, sem DoT aplicado ao alvo. Funeral Bell usa origem fixa do chefe durante o aviso; Final Toll marca até três posições de heróis distintos mais próximos, sem hit duplicado em interseção. Soul Chains escolhe posição de um herói vivo que maximize a quantidade de heróis recrutados vivos no círculo de raio 55 px, desempate por proximidade ao chefe e ID, fixa centro durante aviso; não puxar/prender heróis. Sem heróis elegíveis, não iniciar especial; básicos preservados. Avisos não seguem alvos depois de fixados. Reutilizar escudos e redução de dano já validados; respeitar política vigente para invocações aliadas, sem XP extra.

**Prison of the Damned:** no máximo duas resoluções de invocação por encontro, inclusive resolução bloqueada, uma unidade Skeleton Warrior e uma Skeleton Crawler por resolução, máximo quatro spawns bem-sucedidos acumulados. Usar fichas e IDs oficiais, Lightweight Enemy System E11/E08.1, posicionamento válido marcado no aviso (revalidar no spawn), cap técnico vigente; descartar posições inválidas sem rerrolar durante a execução, sem fila, dívida ou compensação. Contador pertence à instância do chefe e não reinicia por morte de reforço, pausa ou alteração de alvo. Cancelamento por morte não gera spawn. Não ligar Enemy Director ordinário; sobreviventes mantêm regra de comuns vivos na arena após morte do chefe/transição. Baixa normal de cada reforço gera 1 Ashes e 1 XP coletiva (modificadores vigentes), uma vez, sem prêmio especial, total base máximo 4 Ashes/4 XP por herói elegível oriundo dessa habilidade. Não conceder por despawn ou cancelamento. Não criar nova espécie/IA. Sem reforços para Zyrax/Dolmorr.

**Integração:** Depth III seleciona uniformemente um dos três Greater elegíveis, fixa ID no início da fase, sem reroll em retry de spawn; reutilizar aviso de chegada, cessação de emissão ordinária aos 240 s e HUD com duas caveiras. Depth I/II preservadas, IV/V provisórias. +10 XP coletiva pela baixa do chefe conforme P06, gate de confirmação provisório até P08.4; nenhum novo baú/recurso permanente. Assets oficiais existentes e efeitos provisórios leves quando necessário. Testes focados dos seis especiais, seleção/pausa/escopo, contagem finita de reforços (incluindo posições bloqueadas e morte), integração III e regressão P08.1. Meta 45–90 s como referência futura, não hard timer ou obrigação de medir toda a jornada. Não balancear definitivamente nesta entrega.


## 9. P08.3 — Baseline operacional proposto para Supreme Bosses (13/12/2026)

P08.2 aprovada pelo desenvolvedor conforme resumo de validação. P08.3 autorizada no escopo; parâmetros abaixo são proposta configurável para aceite ao enviar o prompt, não balanceamento validado. Fichas básicas fixas conforme Enemy Catalog: Aureth (90 HP, 3 ATK, MOVE 45, intervalo 1,30 s), Thal’Zerath (110 HP, 3,2 ATK, MOVE 38, intervalo 1,45 s), ambos melee alcance 48 px.

| Chefe / habilidade | Dano por alvo | Geometria | Aviso | Execução | Recovery | Cooldown após recovery |
|---|---:|---|---:|---|---:|---:|
| Aureth / Fallen Judgment | 3,5 | Retângulo frontal 150 × 90 px | 2 s | Impacto único, sem deslocamento | 0,75 s | 11 s |
| Aureth / Sacred Rupture | 2 por explosão | Até 3 círculos fixos de raio 36 px | 2,2 s antes da primeira explosão | Explosões em sequência, 1,5 s entre impactos | 0,75 s após último impacto | 16 s |
| Aureth / Broken Halo | 3 | Anel centrado no chefe, raios interno 40 px e externo 112 px | 2 s | Impacto único no anel, centro e exterior seguros | 0,75 s | 13 s |
| Thal’Zerath / Profane Flames | 1,25 por pulso | Até 2 círculos fixos de raio 44 px | 2 s | 6 s, 6 pulsos a cada 1 s ativo, sem hit em t=0 | 0,75 s após criação | 16 s |
| Thal’Zerath / Inquisition | 4 | Círculo fixo de raio 32 px, dirigido a um herói prioritário | 2,2 s | Impacto único somente no herói selecionado se vivo e ainda na área | 0,75 s | 11 s |
| Thal’Zerath / Forbidden Ritual | — | Até 3 marcadores válidos próximos ao chefe, anel 48–110 px | 2,5 s | Até 3 spawns de comuns, sem dano de impacto | 0,75 s | 20 s |

**Execução compartilhada:** reutilizar P08.1/P08.2, com três cooldowns independentes e uma sequência exclusiva por chefe. Mesma política de relógios ativos, prioridade do especial pronto há mais tempo, desempate pela ordem da tabela, início com cooldown completo, recarga após recovery, 2 s ativos mínimos entre fim do recovery e próximo especial. Básicos e perseguição suspensos durante aviso/execução/recovery, não durante a duração independente das áreas persistentes. Sacred Rupture mantém a sequência exclusiva até a última explosão, sem básicos ou outro cast entre impactos. Nenhum especial direto contra torre; básicos e interação de dano aliado preservados. Sem heróis recrutados vivos, não iniciar especial; básicos contra alvos válidos. Pausa, cartas e mira congelam todos os relógios, sequências e áreas; morte/encerramento cancela avisos, impactos restantes e áreas próprias, sem hits tardios, preservando política vigente das áreas dos heróis/cartas. Sem status negativos, puxão, imobilização, knockback ou nova IA comum.

**Alvos e geometria:** Fallen Judgment fixa origem e direção do herói recrutado vivo mais próximo no início do aviso. Sacred Rupture fixa até três centros de heróis vivos distintos por proximidade; mostrar todas as áreas desde o aviso, indicar ordem de explosão e remover cada marca após seu impacto. Primeira explosão aos 2,2 s, demais em 3,7 e 5,2 s ativos contados do início do aviso, se houver centros; cada explosão acerta uma vez cada alvo aliado elegível na sua área, podendo receber hits em explosões distintas. Não duplicar círculo com centro coincidente; não inventar explosões sem alvo para preencher quantidade. Broken Halo fixa origem no chefe parado; hit na faixa real entre raios, sem dano dentro do raio interno ou fora do externo conforme convenção geométrica vigente; visual demarca ambas as bordas. Profane Flames fixa até dois centros distintos de heróis vivos próximos; áreas de um mesmo cast compartilham deduplicação por pulso (sobreposição não duplica dano), reavaliar alvos em cada pulso; sem DoT vinculado a entidade. Inquisition seleciona maior ATK efetivo de herói recrutado vivo no início do aviso, desempate por proximidade/ID estável, fixa posição e identidade; marcador identifica alvo e área perigosa, não persegue nem retargeta; se alvo sair da área ou morrer, não acertar outro herói. Sem obrigar esquiva simultânea de todos. Reutilizar escudos, redução de dano e convenção de colisão vigentes. Parâmetros de reação e pressão são hipóteses de playtest, não garantia de justiça.

**Forbidden Ritual:** reutilizar mecanismo de reforços de Nethrion. Até duas resoluções por encontro, inclusive resolução bloqueada, até três spawns por resolução (um Purple Insect Demon, até dois Undead Hounds), máximo seis bem-sucedidos acumulados. Fichas/IDs fixos do catálogo, E11/E08.1; marcar posições válidas no aviso, revalidar na execução e respeitar capacidade técnica. Descartar posições bloqueadas sem retry durante execução, fila ou dívida. Sem reset de contador por morte de reforço; sobreviventes permanecem conforme regra de comuns. Cada baixa normal concede 1 Ashes e 1 XP coletiva base (modificadores vigentes), uma vez; sem crédito por despawn/cancelamento, máximo 6 Ashes e 6 XP base por herói elegível por encontro oriundas desta habilidade. Sem ativação do Director ordinário, nem reforços de Aureth.

**Integração:** seleção uniforme de Aureth ou Thal’Zerath na Depth IV, ID fixado conforme P08.2; aviso aos 240 s com fim de emissão ordinária, HUD com três caveiras, sprites oficiais se disponíveis. Manter I–III aprovadas, V provisória, XP de chefe e confirmação provisória; nenhum baú definitivo ou vitória definitiva. Hero Lab → Unidades → Inimigos com executor compartilhado e isolamento. Testes focados: seis especiais, sequência e cancelamento intermediário, anel e centro seguro, overlap por pulso, escape/óbito do alvo prioritário, limites de reforços/posições bloqueadas, seleção IV, HUD, pausa e transição; regressões dos mecanismos reutilizados. Meta 60–120 s é referência de balanceamento futuro, não hard timer. Sem calibração definitiva, relíquias, Demon Lord ou alterações de produção.


## 10. P08.4 — Entrega diferida de recrutamento do baú (13/12/2026)

Complementa o fluxo da seção 5, exclusivamente quando não há posição válida para o recruta. A implementação no playtest isolado foi relatada como validada na fixture que reproduzia o softlock; aceite integral P08 pendente. Continue confirma o baú e os recursos temporários uma vez, preserva o herói sorteado em fila da run e libera cartas/transição. Se houver posição válida, permanece o recrutamento imediato. Fila tem prioridade sobre recrutamentos opcionais; busca a cada 1 s de simulação ativa, sem reroll ou alteração de colisão. Materialização via recrutamento existente, nível 1, XP zero, passivas vigentes; indicador localizado EN/PT-BR. Pendências não materializadas são descartadas ao encerrar a run, sem compensação adicional ou reserva permanente. Preservar crédito terminal, abandono e isolamento. Não interpretar correção como autorização de migração ou ativação em produção.


## P14.1 — Discussão inicial do Demon Lord (13/12/2026) — proposta superada

P13 aprovada integralmente. P14.1 em discussão com o desenvolvedor, sem autorização de implementação. Base vigente: Depth V garantida após 240 s de hordas; referência de duração 120–180 s, sem hard timer ou escala dinâmica; vitória com torre viva, derrota simultânea prioritária, sem novas cartas após terminal. Proposta inicial para discussão (não aprovada): duas fases com limiar em 50% HP, sem cura ou invulnerabilidade; ficha inicial de playtest 200 HP, ATK 3,5, MOVE 35 px/s, intervalo básico 1,5 s e alcance 56 px. Três especiais reutilizando infraestrutura de telegraph/execução/recovery: Abyssal Cleave (frontal), Soul Rupture (área fixa sob alvo prioritário) e Cataclysm (fase 2, setores perigosos com região segura, sem exigir esquiva simultânea de todos). Sem reforços novos, dano especial direto à torre, reset ou hard timer na proposta. Atributos e parâmetros são hipóteses, dependem de aceite e calibração; não implementar. Recompensa final ainda pendente de decisão: proposta 20 Ashes e 25 Hero Souls, sem recrutamento em arena após vitória; esclarecer exceção ao contrato garantido ou entrega para próxima run antes de autorizar. Nenhuma relíquia final por padrão. Validar arte existente, escala, avisos, geometria, seleção, cadências, reação considerando reposicionamento, fase, terminal e recompensa única em especificação posterior. P14.2–P14.5 não autorizadas. [Plano Operacional](operational-development-plan.md).


## P14.1 — Direção revisada do Demon Lord (14/12/2026)

**Direção definida pelo desenvolvedor:** chefes não exigem esquiva manual; o desafio é composição de equipe, decisões estratégicas e capacidade de sustentar o combate. Demon Lord é poderoso, lento, persegue sempre o herói recrutado vivo mais próximo (reavaliar alvo conforme IA compartilhada; empate estável), usando ataques básicos melee; quando não há herói vivo, persegue e ataca a torre. Se surgir novo herói vivo, retomar prioridade aos heróis. Manter política vigente de dano a invocações aliadas, sem usar invocações como prioridade de perseguição. Exatamente dois especiais de área: meteoro em local aleatório da arena e explosão circular centrada no próprio chefe. Sem requisito de escapar, sem Cataclysm/setores seguros, Abyssal Cleave ou Soul Rupture da proposta superada. Não bloquear o reposicionamento existente. Sem alteração dos oito chefes regulares nesta etapa.

**Baseline de playtest aprovada pelo desenvolvedor em 14/12/2026:** fase única, sem cura, invulnerabilidade, enrage ou reforços. 200 HP, ATK 3,5, MOVE SPD 35 px/s, intervalo básico 1,5 s, alcance 56 px. Meta de duração 120–180 s permanece referência de balanceamento (não cronômetro ou escala dinâmica).

| Especial | Dano por alvo | Geometria | Aviso visual | Execução | Recovery | Cooldown após recovery |
|---|---:|---|---:|---|---:|---:|
| Abyssal Meteor | 3,5 | Círculo de raio 128 px, centro sorteado na área jogável da arena, sem selecionar herói nem exigir ocupação | 1,5 s | Impacto único no centro fixo | 0,75 s | 10 s |
| Abyssal Burst | 3,0 | Círculo de raio 112 px centrado no chefe, origem fixa durante preparação | 1,5 s | Impacto único em toda a área | 0,75 s | 12 s |

Reutilizar executor de chefes P08, dois cooldowns independentes, relógio ativo, início com cooldown completo, execução exclusiva, prioridade do especial pronto há mais tempo e desempate estável, intervalo mínimo existente de 2 s após recovery. Suspender básicos/perseguição somente durante aviso/execução/recovery conforme P08. Sem especiais quando não há heróis vivos elegíveis; torre ameaçada pelos ataques básicos. Especiais atingem alvos aliados elegíveis na geometria real uma vez por cast, sem dano direto à torre, status, knockback, área persistente ou nova IA. O meteoro pode cair em região vazia; não rerrolar por ausência de alvos. Aviso é feedback, não requisito de esquiva; dano inicial deve ser avaliado com equipe sem reposicionamento defensivo, sem exigir vitória de qualquer composição. Pausa/choice/aim congelam relógios; morte ou encerramento cancelam efeitos pendentes. Preservar E11/E08.1 e demais regras vigentes.

**Encerramento e recompensa:** Depth V após 240 s de hordas, boss garantido, cessar spawns ordinários e manter sobreviventes. Vitória com torre viva, derrota simultânea prioritária; +10 XP coletiva conforme regra vigente na baixa elegível, reconciliação terminal única, sem novas cartas ou profundidade. Recompensa final aprovada: 20 Ashes e 25 Hero Souls, sem contrato final (exceção à regra dos baús intermediários), sem relíquia e sem recrutamento pós-vitória. Apresentação: usar arte oficial existente se disponível, barra de HP e avisos legíveis; não criar arte nem nova mecânica. Nomes, valores numéricos, fase única e recompensa aprovados como baseline configurável, não balanceamento definitivo. P14.1 aprovada; exclusivamente P14.2 autorizada no playtest isolado; P14.3–P14.5 não autorizadas. EN-only, Hero Lab compartilha runtime, sem saves reais. [Plano Operacional](operational-development-plan.md).


## P14.1 — Aceite integral e autorização P14.2 (14/12/2026)

O desenvolvedor aprovou integralmente a direção revisada, os atributos, os dois especiais, a fase única e a recompensa terminal de 20 Ashes/25 Hero Souls sem Soul Contract ou relíquia. A seção revisada de 14/12/2026 é a especificação vigente e prevalece sobre propostas anteriores. Somente P14.2 autorizada: substituir encerramento diagnóstico Depth V pelo Demon Lord real no playtest isolado, reutilizar executor de chefes e terminal transacional, oferecer diagnóstico Hero Lab compartilhado. Não reimplementar chefes regulares, criar fases, efeitos, reforços ou mecânicas adicionais. Recompensa única apenas em vitória elegível (derrota simultânea prevalece); reconciliar drops e demais deltas pelo contrato terminal existente, sem novas cartas, contratos, profundidades ou crédito duplicado. Preservar Sanctuary Stone, XP, Bestiary e demais efeitos aprovados nos respectivos gatilhos, sem resgatar torre destruída; Hero Lab não concede progresso. Testar casos focados de alvos, geometrias, relógios, cancelamento, transição final, vitória/derrota/simultaneidade, idempotência e isolamento. Sem balanceamento definitivo, benchmark amplo ou migração real. EN-only, reutilizar assets oficiais disponíveis, declarar fallback visual. [Plano Operacional](operational-development-plan.md).


## P14.2 — Validação funcional do Demon Lord (14/12/2026)

Conforme resumo do Codex, Demon Lord implementado na Depth V com fase única, sprites oficiais e Abyssal Meteor/Abyssal Burst; Hero Lab compartilha executor. Troca de alvo, básicos, geometria, dano, cooldowns, pausa e cancelamento passaram. Vitória com torre viva, recompensa única e derrota simultânea nas duas ordens validadas; HUD, aviso de ataque e resultado inspecionados em EN. Fixture acelerada, sem calibração da duração. Sem inspeção independente ou comprovação de todos os casos específicos não discriminados no resumo. Parecer favorável; P14.2 aguarda aceite explícito, P14.3–P14.5 não autorizadas. Sem migração real.


## Aceite P14.2 e balanceamento P14.3 (14/12/2026)

O desenvolvedor aprovou integralmente P14.2 com base no relato de testes e inspeção. A ficha do Demon Lord permanece baseline configurável; nenhuma alteração numérica foi aprovada nesta atualização documental. P14.3 autorizada em perfil isolado para medir duração, dano, sobrevivência e sustentabilidade dos confrontos em composições e níveis de metaprogressão representativos, com ajustes seletivos fundamentados e comparação antes/depois. Durações da seção 1 são referências, não metas rígidas; não exigir esquiva manual, escala dinâmica, fases, reforços ou novos especiais. Preservar recompensa terminal aprovada e prioridade de derrota simultânea. [Plano Operacional](operational-development-plan.md). EN-only; P14.4/P14.5, migração real e produção não autorizadas.


## P14.3 — Evidências amostrais de balanceamento dos chefes (14/12/2026)

Conforme relato do Codex, Lesser em seed 704: Mid 13,95→11,32 e 14,40→9,85 s; Late 8,45→8,60 s após ajuste experimental da Soul Bar. Demon Lord seed 704, fixture de 18,03 s com oito heróis de níveis 3–5: vitória em 11,02 s de chefe, torre 39,6/39,6, zero perdas, sem esquivas manuais, 20 Ashes/25 Hero Souls consolidados. Atributos dos chefes preservados. Resultados abaixo das referências de duração não comprovam duração típica nem dificuldade de outras composições; não impor duração mínima ou recalibrar por uma amostra. Parecer favorável ao aceite P14.3 no escopo amostral, sem alegar balanceamento global. Aguarda aceite explícito; P14.4/P14.5 não autorizadas.


## Boss Encyclopedia — V2 (19/12/2026)
[Enciclopédia visual e técnica](https://codex-game-studio.vercel.app/ashen-souls/boss-encyclopedia.html). Catálogo V2 e baselines históricos apresentados separadamente; divergências de HP e profundidade pendentes de reconciliação. Demonstrações esquemáticas, assets estáticos e validação de animações/VFX pendentes. Nenhuma mudança de gameplay autorizada por esta documentação.

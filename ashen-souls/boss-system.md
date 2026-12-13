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
Todo chefe regular tem ataque básico e habilidade(s) especial(is) característica(s): uma nos Lesser, duas nos Greater, duas ou três nos Supreme (três propostas para os dois atuais). Demon Lord terá fases e mecânicas próprias, ainda não especificadas. Dano, área, cooldown, duração, alcance, animações, seleção de alvos, regras de torre, limites de invocação e demais parâmetros serão definidos posteriormente. Não reaproveitar as habilidades dos heróis como se fossem regras de boss.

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

Ataques especiais seguem preparação → telegraph visual → execução/efeito → recuperação. Demarcar a geometria real da área perigosa (cone, círculo, trajeto etc.) antes do dano; aviso legível entre hordas e efeitos. Garantir possibilidades reais de resposta com movimentação autônoma e cooldown global de reposicionamento: não pressupor controle direto ou esquiva simultânea de todos os heróis; evitar ataques injustos ou inevitáveis de alto dano. Parâmetros de aviso e janelas de reação a testar. Dano em áreas persistentes sobre heróis não exige reintroduzir status negativos nos inimigos comuns.

## 4. HUD
Aviso de chegada; nome do chefe e barra global de HP no HUD; 1–3 caveiras sobre o sprite dos chefes regulares. Contagem regressiva substituída por Boss Encounter durante o confronto; apresentar Boss Defeated após morte. Demon Lord recebe apresentação singular; iconografia final em aberto. HUD não deve ocultar a arena.

## 5. Recompensas e transição
| Chefe | Contrato garantido (1) | Hero Souls | Ashes | Relíquia |
|---|---|---|---|---|
| 1 caveira | Common | 5 | 10 | Não |
| 2 caveiras | Rare | 10 | 10 | Possível |
| 3 caveiras | Epic | 15 | 10 | Não |

Recompensa de Demon Lord especial será detalhada com pós-vitória, preservando o compromisso de recompensa de chefe final; não inventar tier ou valores. Relíquias exclusivamente de baús de duas caveiras; não equipar automaticamente durante a run. Quantidades acima aprovadas como baseline configurável para playtest; descoberta de relíquia aprovada em [Relic System 1.0](relic-system.md): primeira garantida, 40% base, garantia após duas falhas elegíveis consecutivas, sem duplicatas. Recompensa final pendente. Quatro baús intermediários: 40 Ashes, 35 Hero Souls, quatro contratos.

Fluxo intermediário: morte lógica única e +10 XP coletiva para cada herói vivo (antes do baú; sem bônus por golpe final ou crédito de comum) → Boss Defeated → interface de baú e recompensa com Continue (simulação pausada) → confirmar uma única vez, utilizar automaticamente 1 contrato sem moeda (herói nível 1, XP 0, sem XP retroativa do chefe), contabilizar Hero Souls e Ashes; 10 Ashes alimentam também Soul Bar, registrar relíquia permanente e contador de proteção uma única vez se elegível, conforme resultado fixo do baú → resolver escolhas de cartas pendentes sequencialmente, inclusive mira → transição visual e breve respiro → nova fase de hordas. Não iniciar relógio de transição enquanto houver confirmação/cartas pendentes. Não abrir contrato manualmente nem curar/ressuscitar automaticamente os demais heróis. Sanctuary Stone, quando equipada, é exceção de cura da torre viva (15% do HP máximo na morte lógica do chefe); não alterar prioridade de derrota simultânea. Valores de exemplos de UI não constituem balanceamento. Vitória final encerra a run, sem abrir cartas ou iniciar nova profundidade. Prioridade de derrota simultânea, persistência em abandono/crash e entrega terminal devem respeitar o contrato de encerramento; detalhar tratamento do contrato final posteriormente.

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

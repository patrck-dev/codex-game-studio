# Ashen Souls — Run Progression 1.1 · Estrutura e progressão da partida

**12/12/2026 — Estrutura aprovada pelo desenvolvedor.** Especificação de design, não comprovação de implementação. Prevalece sobre o escalonamento legado por cristais, ondas com pausas e a proposta anterior de reforços comuns durante chefes. Complementa o [Master GDD 0.28](index.html).

## 1. Visão e loop
Battle é o único modo inicial. Santuário → adquirir Soul Contracts e equipar relíquias (snapshot na preparação, sem troca durante run) → preparação na arena/reencarnação automática → Batalhar → hordas contínuas, cartas, XP, eventos e chefes → resultados → metaprogressão → próxima tentativa. A arena é contínua; não trocar de cena nem reiniciar torre, heróis, posições ou buffs aplicáveis entre profundidades. Torre destruída = derrota; Demon Lord derrotado com torre viva = vitória; derrota simultânea tem precedência como baseline. A perda de todos os heróis não encerra a run enquanto a torre estiver viva.

**Assets visuais das cinco profundidades:** [Biomes — Visual Assets 1.0](biomes-visual-assets.md) (seleção artística; integração pendente).

## 2. Profundidades e tempo
| Depth | Hordas (tempo efetivo) | Chefe principal |
|---|---:|---|
| I | 4 min | 1 caveira |
| II | 4 min | 1 caveira |
| III | 4 min | 2 caveiras |
| IV | 4 min | 3 caveiras |
| V | 4 min | Demon Lord (garantido) |

Cinco profundidades como baseline aprovado; total de 20 minutos de hordas mais duração dos confrontos e transições. Estimativa de 25–30 min de combate completo, não limite rígido nem duração garantida. Cada chefe intermediário sorteado entre elegíveis da dificuldade indicada, sem repetição na mesma run; classificação aprovada em [Boss System 1.0](boss-system.md); pesos a definir. Não iniciar a próxima profundidade por tempo: somente após derrotar o chefe principal. Os 4 minutos são relativos à fase de hordas de cada profundidade, não aparições em minutos absolutos da run. O relógio de combate conta apenas tempo de simulação ativa; congela durante pausa manual, cartas e mira. Cronômetro de hordas não avança durante chefe ou transição. Sem limite de tempo rígido para derrotar chefe como baseline inicial.

## 3. Enemy Director
- Controla quais inimigos entram, quando, em que quantidade, composição, frequência e locais válidos de spawn, considerando profundidade, tempo de hordas, catálogo elegível, eventos autorizados e quantidade de entidades vivas.
- Inimigos comuns avançam continuamente. Não há ondas discretas que esperam a arena esvaziar nem intervalos regulares sem combate.
- Inimigo tem nível e atributos próprios fixos no catálogo. Não alterar HP máximo, ATK, MOVE SPD, cadência, alcance ou outros atributos por tempo, profundidade, poder do jogador, recorde, composição, escala ou multiplicador de spawn. Enemy Level não é Run Depth. HP atual pode variar naturalmente em combate. Balanceamento editorial posterior do catálogo é permitido mediante aprovação; não é escalonamento dinâmico.
- Dificuldade emerge da introdução de inimigos mais fortes, mistura de perfis, quantidade e frequência, sem inflar atributos. Preservar Lightweight Enemy System, IA e limites técnicos. Limite simultâneo será determinado por medição; meta técnica de 500 comuns a 60 FPS em combate completo não equivale a cap aprovado.
- Progressão permanente deve facilitar os trechos iniciais. Eventos surpresa podem variar conforme conquistas/poder permanente e aparecer mais cedo (ex.: invasão nos primeiros 8 minutos); não modificar a dificuldade-base dos mesmos trechos nem escalar atributos. Critérios de elegibilidade, invasões e desbloqueio de chefes secretos ficam explicitamente fora do escopo atual. Não implementar esses gatilhos ainda.

### Distribuição aprovada (Enemy Catalog & Balance 1.2)
- Depth I: predominantes L1–2; sem secundários. Depth II: L3–4 + L1–2; Depth III: L5–6 + L3–4; Depth IV: L7–8 + L5–6; Depth V: L9–10 + L7–8. Introduzir seis novos tipos por etapa; variar pesos continuamente durante os 240 s. Níveis mais antigos podem retornar por eventos, não pelo pool ordinário.
- Threat Cost inicial = Enemy Level. O Enemy Director compõe grupos elegíveis por orçamento crescente, respeitando quantidade de vivos e limites técnicos. Custo por tipo e curva de orçamento configuráveis; valores/ritmo a calibrar, não escalar pelo poder do jogador nem alterar atributos.
- Cinco famílias: Equilibrado, Ágil, Resistente, Brutamontes, Atirador (inclui conjurador). São classificações de composição, não novas IAs. Apenas Melee/Ranged de alvo único em comuns, sem especiais.
- Cada inimigo comum concede 1 Ashes independentemente do nível ou profundidade; valor configurável, separado do Threat Cost. Calibrar quantidade/frequência das hordas com a Soul Bar. Ver [Enemy Catalog & Balance 1.1](enemy-catalog.md).

## 4. Fases da profundidade
1. Horde Phase: spawns contínuos por 4 minutos. Eventos exclusivamente naturais seguem [World Events 1.1](world-events.md): uma tentativa e no máximo uma ocorrência por Depth, somente após o aquecimento inicial (baseline 120 s ativos e primeiras hordas), no máximo uma repetição de tipo na run inteira, um ativo, intervalo mínimo de 30 s, bloqueio a partir de 180 s. Não fazem parte das cartas. Hordas continuam; eventos não prolongam etapa nem condicionam avanço. Nenhum evento durante chefes/transições.
2. Boss Warning: aviso visual/sonoro de chegada, sem interromper indevidamente o combate; duração a definir.
3. Boss Phase: ao chefe surgir, cessar imediatamente os novos spawns ordinários do Enemy Director e não enfileirar reforços para despejo posterior. Inimigos vivos permanecem e podem ser eliminados; não apagar entidades. Somente chefes com mecânica explícita poderão invocar reforços próprios (Nethrion e Thal’Zerath; limites a definir); não usar hordas regulares durante a luta. Cartas, XP e reposicionamento permanecem operantes; morte lógica do chefe concede +10 XP coletiva aos heróis vivos antes da entrega do baú. Herói reencarnado pela recompensa não recebe XP retroativa. Ver [Hero Progression 1.1](hero-progression.md).
4. Boss Defeated: anunciar a derrota, entregar recompensa única em interface pausada de baú; confirmar, reencarnar herói, contabilizar recursos e resolver escolhas pendentes antes da transição de chefes intermediários. Sem cura integral, ressurreição ou reset automático; Sanctuary Stone equipada restaura 15% do máximo da torre viva ao derrotar chefe, conforme Relic System. Recompensa de chefe final integra encerramento/vitória, sem nova profundidade.
5. Depth Transition: breve respiro de hordas, cenário muda suavemente (chão, iluminação, decoração, paleta, áudio); novas hordas surgem gradualmente. Janela inicial proposta de aproximadamente 10 s, a calibrar; não é pausa geral de simulação obrigatória. Nenhuma pausa tradicional entre ondas. A próxima fase de 4 minutos começa quando a transição termina; preservar entidades e efeitos.

## 5. Recompensas
Cada chefe intermediário derrotado entrega um baú com exatamente 1 Soul Contract, uma quantidade de Hero Souls (Almas de Herói) e 10 Ashes (Cinzas). Demon Lord é exceção: recompensa terminal de 20 Ashes e 25 Hero Souls, sem contrato ou relíquia. Relíquia possível exclusivamente em baú de chefe de 2 caveiras; não conceder relíquia por chefe de 1 ou 3 caveiras nem Demon Lord por padrão. Contrato de chefe regular: Common (1 caveira), Rare (2), Epic (3). Hero Souls: 5/10/15 conforme 1/2/3 caveiras; Ashes: 10 em cada chefe regular. Números iniciais configuráveis para playtest; relíquia conforme [Relic System 1.0](relic-system.md): primeira garantida, 40% base depois, garantia após duas falhas consecutivas, sem duplicatas. Fluxo aprovado: interface pausada de recompensa → Continue → contabilização única e reencarnação automática → cartas pendentes → transição. Recompensa final especial definida em P14.1; não abrir cartas após vitória. Ver [Boss System 1.0](boss-system.md). Não duplicar recompensas; contrato utiliza fluxo automático vigente, sem custo em moedas, sem abertura manual do contrato. Não confundir a interface de entrega do baú com a utilização do contrato.
Recompensas de chefes secretos ou invasões ficam em aberto.

## 6. HUD e feedback
Topo: profundidade atual e total (I/V etc.), nome da região quando definido, tempo total de combate, contagem regressiva para próximo chefe durante hordas, indicador de progresso dos marcos/chefes e Soul Bar apenas com preenchimento visual, sem valor atual/limiar numérico. Durante chefe, substituir contagem por estado de confronto; durante transição, mostrar avanço. HUD de recursos da run: Ashes e Hero Souls distinguíveis. Torre com barra de HP; heróis com HP, carga de skill, pequeno indicador de nível, XP detalhada em tooltip e aura no nível 5; cooldown de reposicionamento; chefe com nome e barra global de HP no HUD, 1–3 caveiras sobre sprite. Aviso de derrota e baú, feedback de transição e painel lateral de evento (objetivo, tempo restante, progresso, recompensa), notificações sem pausa ou obstrução da arena. Resultados: vitória/derrota, profundidade, duração, chefes, inimigos, recursos, almas despertas e relíquias. Layout final com designer; valores de interface ilustrativos não fixam balanceamento.

## 7. Progressões independentes
| Sistema | Gatilho |
|---|---|
| Run Depth | Derrota de chefe principal |
| Hordas | Tempo ativo da fase + profundidade e catálogo |
| Soul Bar | Ashes absorvidas, sem consumo de saldo permanente |
| Hero Level | XP coletiva +1 por comum, +10 por chefe, para cada herói vivo; nível individual 1–5, limiares 15/40/75/120 |
| Metaprogressão | Melhorias globais, almas despertas, Hero Souls, relíquias, conquistas |

Não existem cristais como recurso do jogo atual, conforme confirmação do desenvolvedor. Ashes são absorvidas pela torre, alimentam a Soul Bar e compram melhorias globais. Hero Souls são outro recurso, destinado às melhorias individuais dos heróis despertos. Não vincular a dificuldade ao total de Ashes coletadas.

## 8. Aceite futuro
Validar 5 profundidades, 240 s de hordas por etapa, relógios congelados durante pausas, início de chefe único, cessação de spawns ordinários, exceções somente específicas do chefe, avanço após morte, transição contínua, atributos fixos por tipo, recompensas únicas e relíquia somente de 2 caveiras. Testar derrota durante chefes e transições, vitória, simultaneidade, cartas e coleta, cap e desempenho. Hero Lab não altera saves. [Bestiary 1.0](bestiary-system.md): consolidar mortes por espécie no encerramento normal (inclusive derrota) uma vez, passivas novas válidas apenas na próxima run; sem salvar por morte. Preservar combate existente até integração validada. Eventos secretos, calibração de recompensas/curva de spawns, biomas e pós-vitória seguem pendentes.


## Referência visual da torre central
[Central Tower — Visual Assets 1.0](tower-visual-assets.md): estados de conservação, Idle, Attack, plataforma e chamas ambientais; apresentação visual e integração pendente, sem alterar regras de derrota ou continuidade da arena.


## P14.1 — Direção de combate revisada (14/12/2026)

O desenvolvedor definiu que confrontos de chefes não dependem de esquiva manual. Demon Lord, garantido na Depth V, será poderoso e lento, perseguirá o herói recrutado vivo mais próximo e, na ausência de heróis vivos, a torre. Terá somente dois especiais em área: meteoro em posição aleatória da arena e explosão circular ao redor do chefe. Reposicionamento existente permanece disponível, com ênfase nas hordas; não exigir reação defensiva para balancear o confronto. Preservar regras de encerramento e prioridade de derrota simultânea. Ficha, cadências, fase única e recompensa final aprovadas em [Boss System — P14.1](boss-system.md) em 14/12/2026. Somente P14.2 autorizada no playtest isolado; nenhum retrabalho dos chefes regulares nesta decisão.


## P14.2 — Encerramento definitivo autorizado (14/12/2026)

P14.1 aprovada. Substituir final diagnóstico Depth V pelo confronto garantido após 240 s de hordas. Vitória somente com torre viva; derrota simultânea prioritária, sem recompensa do Demon Lord nesse caso. Baixa elegível preserva +10 XP coletiva e efeitos vigentes; reconciliar terminal normal uma vez, com bônus final de 20 Ashes e 25 Hero Souls apenas em vitória. Sem contrato final, relíquia, novas cartas, nova profundidade ou recrutamento pós-vitória. Reutilizar UI de resultados e retorno ao Santuário; não criar novo fluxo de metaprogressão. Hero Lab compartilha combate sem progresso permanente. P14.3–P14.5 não autorizadas; sem migração real.


## P14.2 — Vitória funcional validada no playtest isolado (14/12/2026)

Conforme relato do Codex, Demon Lord encerra Depth V, vitória com torre viva concede recompensa final única, derrota simultânea prevalece nas duas ordens testadas; sem contrato, relíquia ou nova escolha de carta. Falha de gravação, retry e recarga preservaram crédito único. Vitória e retorno ao Santuário inspecionados em EN. Fixture acelerada não comprova jornada natural ou balanceamento. P14.2 aguarda aceite explícito; sem migração real.


## Aceite P14.2 e autorização P14.3 (14/12/2026)

P14.2 aprovada expressamente pelo desenvolvedor. P14.3 autorizada exclusivamente em perfis descartáveis para baseline quantitativa de jornada, combate, economia e metaprogressão e ajustes seletivos com evidências, conforme [Plano Operacional](operational-development-plan.md). Três perfis representativos, seeds/decisões reproduzíveis; preservar tempos lógicos, cinco profundidades, 240 s de hordas por etapa, atributos fixos por espécie, 1 Ashes por comum e contrato terminal. 25–30 min e 15–25 escolhas são referências de playtest, não metas obrigatórias. Não exigir vitória do perfil inicial, esquiva de chefes, escala dinâmica ou alterar mecânicas. Comparar parâmetros antes/depois, declarar limitações das amostras/fixtures. EN-only, sem P14.4/P14.5 ou migração real.

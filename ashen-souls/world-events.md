# Ashen Souls — World Events 1.0 · Dynamic Events & Encounters

**12/12/2026 — Catálogo inicial, regras e parâmetros aprovados pelo desenvolvedor.** Valores configuráveis para playtest; implementação e validação pendentes. Complementa [Master GDD 0.25](index.html), [Run Progression](run-progression.md), [Roguelike Cards 1.2](roguelike-cards.md), [Enemy Catalog](enemy-catalog.md) e [Ashes & Hero Souls](ashes-system.md). Não implementar invasões, chefes secretos ou novos eventos sem especificação própria.

**Assets visuais:** [especificação, inventário e dependências técnicas](world-events-visual-assets.md).

## 1. Princípios e origens
Eventos opcionais criam riscos, oportunidades e decisões de posicionamento. Podem surgir naturalmente ou pela seleção de uma carta World Event; ambas as origens usam a mesma lógica, duração, condições e recompensas. A partida e as hordas regulares continuam durante os eventos; não pausar ao iniciar/concluir/falhar, não prolongar profundidade, não condicionar avanço ao sucesso. Secret Events são extensão futura.

## 2. Catálogo inicial

| ID estável sugerido | Evento | Duração máxima | Sucesso | Recompensa de sucesso |
|---|---|---:|---|---|
| cursed_altar | Cursed Altar / Altar Amaldiçoado | 45 s | Destruir altar | 3 Hero Souls + 5 Ashes |
| forgotten_treasure | Forgotten Treasure / Tesouro Esquecido (Sealed Chest) | 40 s | Completar abertura por proximidade | 1 recompensa aleatória |
| treasure_goblin | Treasure Goblin / Goblin do Tesouro | 30 s | Derrotar antes da fuga | 2 Hero Souls + 15 Ashes totais |
| abyssal_portal | Abyssal Portal / Portal Abissal | 45 s | Eliminar todos os inimigos do portal | 5 Hero Souls + 5 Ashes adicionais |

### 2.1 Cursed Altar
Objetivo destrutível, HP 20. Surge em posição válida aleatória visível, recebe ataques normais dos heróis, sem criar comportamento de IA dos comuns. Invoca até 3 grupos de 3 inimigos, intervalo 10 s, máximo total 9. Avisar visualmente antes de cada spawn. Destruição encerra imediatamente novos spawns e concede recompensa única. Se expirar, desaparecer sem recompensa de conclusão. Inimigos já gerados permanecem e concedem 1 Ashes e XP coletiva normalmente quando derrotados. Altar é objetivo de evento, não inimigo comum; não gerar drop/XP extra por sua destruição. Seleção exata de tipos e momento do primeiro grupo são parâmetros de integração/playtest ainda a definir; manter atributos fixos do catálogo. Sem invocação infinita.

### 2.2 Forgotten Treasure
Baú não hostil; raio 65 px, requer pelo menos 1 herói recrutado vivo na área por 5 s cumulativos de simulação. Sem herói na área, congelar progresso sem perdê-lo; vários heróis não aceleram. Não bloquear patrulha, ataque ou habilidade. Excluir invocações do progresso de abertura. Duração máxima de 40 s desde início do evento. Ao completar, abrir automaticamente e sortear exatamente uma recompensa mutuamente exclusiva:

| Recompensa | Probabilidade |
|---|---:|
| 10 Ashes | 50% |
| 5 Hero Souls | 30% |
| 1 Soul Contract | 20% |

Contrato de tier sorteado pela tabela da profundidade atual em [Roguelike Cards](roguelike-cards.md), independente dos desbloqueios da loja, consumido automaticamente, sem moedas, herói nível 1 e XP 0. Se não abrir até expirar, remover baú sem recompensa. Não concede relíquia. A carta usa Forgotten Treasure; Sealed Chest é o objeto/denominação histórica, não um quinto evento.

### 2.3 Treasure Goblin
Entidade especial de evento com HP 12 e MOVE SPD 65 px/s, sem ataque a torre/heróis. Percorre a arena antes de fugir por uma extremidade, com pequenas paradas para criar oportunidades de ataque. Alvo válido para ataques de heróis e cartas ofensivas. Não introduzir fuga nos inimigos comuns. Sucesso ao derrotá-lo antes de alcançar a saída ou expirar 30 s; falha ao escapar/expirar. Morte concede 2 Hero Souls, 15 Ashes no total (inclui eventual drop de eliminação, nunca 15+1) e 1 XP coletiva base para cada herói vivo, sujeita aos modificadores de XP vigentes. Fuga não é morte e não concede recursos/XP. Trajeto, pausas e geometria de saída configuráveis; validar possibilidade real de interceptação com IA autônoma e cooldown global de reposicionamento.

### 2.4 Abyssal Portal
Objetivo não destrutível. Libera um grupo finito de inimigos comuns, com aviso de spawn. Contabilizar apenas IDs de inimigos pertencentes à instância do portal.

| Depth | Quantidade total | Níveis candidatos/predominantes |
|---|---:|---|
| I | 6 | L2–3 |
| II | 8 | L4–5 |
| III | 10 | L6–7 |
| IV | 12 | L8–9 |
| V | 15 | L9–10 |

Pode antecipar um nível acima do pool regular (até L10), sem multiplicadores de atributos. Sucesso quando todo o grupo previsto tiver sido gerado e eliminado dentro de 45 s; não concluir antes de gerar todos. Falha ao expirar; fechar portal, cancelar spawns pendentes, manter inimigos já vivos. Cada eliminação concede 1 Ashes e XP coletiva base normal, além da recompensa de conclusão de 5 Hero Souls e 5 Ashes se houver sucesso. Não criar minichefes nesta versão. Pesos entre tipos e cadência exata de emissão a calibrar. Se capacidade técnica impedir emissão de todo o grupo, não ultrapassar cap nem conceder sucesso falso.

## 3. World Event Director
Controlador modular compartilhado entre origens: catálogo orientado a dados, sorteio natural, validação de solicitações de carta, escolha de posição, criação de objetivo e inimigos, relógio de simulação, progresso, sucesso/falha, recompensa idempotente, limpeza e HUD. Solicitar inimigos ao Enemy Director, respeitando capacidade global e ficha fixa. Spawns internos de evento são exceção controlada aos spawns ordinários externos; não alterar a IA dos comuns nem orçamento-base de hordas por poder do jogador. Limites de capacidade, política de reserva/adiamento de spawns dentro da duração e seleção de tipos ainda precisam de calibração; nunca acumular dívida de spawns depois do evento.

## 4. Frequência natural e elegibilidade
Uma tentativa natural por profundidade, em instante aleatório entre 60 e 120 s de Horde Phase (tempo ativo). Chance por tentativa:

| Depth | Chance |
|---|---:|
| I | 30% |
| II | 40% |
| III | 50% |
| IV | 60% |
| V | 60% |

Expectativa de 2,4 eventos potenciais numa jornada que chega às cinco etapas, antes de bloqueios. Se tentativa falhar ou estiver inelegível, descartar, sem acumular ou repetir posteriormente. Sorteio entre eventos habilitados e elegíveis; pesos por tipo ainda não definidos, distribuição uniforme é hipótese inicial de teste. Cartas são oportunidades adicionais, peso-base World Event 5, sem garantia de aparecer.

- Máximo de 1 evento ativo, 1 tentativa natural por profundidade e intervalo mínimo de 30 s entre eventos (convenção técnica inicial: a partir da conclusão/falha anterior, usando tempo ativo).
- Permitir repetir tipo em momentos distintos da run.
- Só iniciar eventos durante Horde Phase; bloquear novos eventos nos últimos 60 s (a partir de 180 s dos 240 s), durante chefes, transições, fim da run e se houver conflito/intervalo. A elegibilidade das quatro cartas usa a mesma validação do diretor. Não oferecer evento cuja ativação seja estruturalmente impossível; não garantir recrutamento ou evento.
- Cartas selecionadas iniciam evento na resolução da escolha; relógio avança somente após retomar simulação. Eventos naturais não pausam a partida. Todos os timers congelam durante pausa, escolha e mira.
- Com duração máxima de 45 s e bloqueio de 60 s, evento termina antes do chefe. Em condição excepcional de transição antecipada ou encerramento, cancelar evento ativo/spawns pendentes sem prolongar profundidade ou disparar novas hordas. Inimigos comuns já presentes mantêm regra normal até término da run. Fim da run encerra eventos e impede novas recompensas de conclusão não conquistadas.
- Falha não encerra a run, não retira recompensas legítimas de mortes anteriores e não concede recompensa de sucesso. Recompensas automáticas sem modal de confirmação. Caso Ashes preencham a Soul Bar, pausa de cartas segue o fluxo normal.

## 5. Posicionamento e interação
Objetivos surgem em posições aleatórias válidas dentro da área visível da arena, fora da região de exclusão da torre, sem sobrepor estruturas ou posições inacessíveis. Considerar área de interação, dimensões da entidade, colisões e rotas. Distâncias/margens exatas configuráveis e pendentes. Aviso de geração de inimigos em altar/portal legível; não gerar sobre heróis de forma injusta. Usar ataques e reposicionamento atuais; não criar controle manual contínuo, anchor territorial, IA independente por comum ou novo sistema de interação obrigatório. Caso não haja posição válida, não oferecer/iniciar evento; validar pré-condições sem perder uma escolha legítima. Fallback técnico de ativação a especificar antes da implementação.

## 6. HUD e feedback
Componente lateral compacto compartilhado: nome/ícone, objetivo breve, tempo restante, progresso pertinente (HP do altar/goblin, progresso de abertura do baú, inimigos do portal restantes), recompensa/possibilidade de recompensa, indicação de localização na arena. Notificação de início, sucesso ou falha e recursos ganhos sem modal ou pausa; cores e texto/ícones distinguem estados. Direção neutra com laranja nas ações principais. Layout final com designer; números e posição do painel nos exemplos visuais não são parâmetros finais. Não confundir cronômetro de evento com Soul Bar (continua exclusivamente visual, sem números).

## 7. Economia e integração
Inimigos comuns gerados por eventos mantêm 1 Ashes por eliminação e 1 XP coletiva base a todos os heróis vivos, qualquer fonte de dano. Goblin é exceção explícita de recompensa especial; altar e baú não geram XP/drop de inimigo. Aplicar modificadores de XP aprovados. Ashes de conclusão entram uma única vez no total da run e na Soul Bar; Hero Souls entram na contabilidade permanente conforme regras de encerramento; contratos automáticos. Não gerar relíquias em eventos. Recompensa de Forgotten Treasure esperada por sucesso: 5 Ashes, 1,5 Hero Souls, 0,2 contrato (expectativas, não entrega fracionária). Quatro chefes intermediários concedem 35 Hero Souls; monitorar contribuição dos eventos para economia e evitar farming. Hero Lab usa mesmas regras sem modificar saldo, descoberta, despertar, recorde ou save real.

## 8. Expansões não aprovadas para implementação
Fallen Hero, Sacred Shrine, Soul Prison, Blood Moon, Demonic Invasion e Secret Encounter são conceitos futuros. Invasões/chefes secretos podem futuramente depender de conquistas e progressão permanente; critérios, recompensas, gatilhos e frequência ainda não discutidos. Não ativar nesta versão. A dificuldade-base e os atributos dos inimigos não se ajustam ao poder do jogador.

## 9. Critérios de aceite futuros
Testar os quatro eventos isoladamente no Hero Lab e em runs reais: natural/carta usam mesmo resolver; frequência e elegibilidade; cap/intervalo e bloqueio pré-chefe; posição válida; pausa e retomada; cada objetivo e falha; limite de 9 do altar; abertura cumulativa sem aceleração; fuga vs morte do goblin; grupo completo do portal; atributos fixos; nenhuma horda durante chefes; nenhum spawn após cancelamento; entrega única e ausência de drop duplicado; loot mutuamente exclusivo do baú e tier correto; XP coletiva; Soul Bar e fila; nenhum drop de relíquia; HUD legível; ausência de progresso permanente no Hero Lab. Medir desempenho, taxa de sucesso por profundidade, recompensas/minuto e interferência na sobrevivência da torre. Não marcar como implementado/testado por aprovação de design.


## 10. P10.1 — Baseline operacional proposto (13/12/2026)

P09 aprovada no playtest isolado. P10 subdividida em P10.1 (World Event Director, altar, baú e duas cartas) e P10.2 (goblin, portal, duas cartas e integração final). Somente P10.1 autorizada no escopo. Parâmetros já aprovados nas seções anteriores permanecem; lacunas abaixo são propostas configuráveis para aceite ao enviar o prompt, não balanceamento final.

**Diretor compartilhado:** catálogo orientado a dados e identidade por run/evento, estados ativo/sucesso/falha/cancelamento, uma tentativa natural por Depth com instante uniforme 60–120 s ativos e chance 30/40/50/60/60%, sorteio uniforme entre tipos habilitados/elegíveis como baseline. Descartar tentativa se falha/inelegível; sem retry ou dívida. Um evento ativo, 30 s ativos desde conclusão/falha até novo evento (mesmo relógio entre profundidades), início somente Horde Phase antes de 180 s. Relógios congelados em pausa/cartas/mira, hordas e combate seguem durante evento, sem pausa própria. Cancelar em terminal/transição excepcional, sem novos spawns/recompensas não conquistadas; preservar comuns existentes. Prioridade de derrota simultânea conforme P01/P08. Compartilhar origem natural/carta, HUD e recompensas idempotentes; diagnóstico Lab com mesma lógica e perfil isolado. Apenas dois tipos habilitados nesta entrega; não iniciar goblin/portal.

**Altar:** HP 20, duração 45 s, objetivo destrutível com targeting/dano de heróis, sem IA de comum, sem XP/drop de morte comum. Três tentativas de grupos de até três nos instantes t=10,20,30 s ativos desde ativação, avisos 1,5 s antes; até nove spawns acumulados, sem geração t=0. Pool proposto: espécies oficiais dos dois níveis predominantes da profundidade (I L1–2, II L3–4, III L5–6, IV L7–8, V L9–10), pesos uniformes entre espécies, IDs fixados por grupo no aviso. Marcar até três posições válidas próximas ao altar (anel inicial 64–112 px, configurável), respeitar exclusão da torre, limites, ocupação e distância segura dos heróis (proposta inicial 32 px do centro do spawn, além dos requisitos de colisão vigentes). Revalidar ao emitir; posições bloqueadas/cap técnico descartam vagas, sem nova tentativa compensatória, reroll ou alteração do orçamento ordinário. Utilizar API Enemy Director/E11/E08.1, manter atributos fixos. Destruição antes de emissão cancela pendentes; conclusão única 3 Hero Souls +5 Ashes; expiração sem bônus, comuns já emitidos permanecem com recompensas normais 1 Ashes/1 XP base por baixa. Destruição no limite: aceitar baixa registrada até o prazo inclusive se run ativa e torre viva, sem spawn adicional; não pagar após falha/cancelamento.

**Baú:** não hostil, raio 65 px, 5 s cumulativos de presença de ao menos um herói recrutado vivo, sem multiplicar progresso ou contar invocações; congelar ausência, sem reset. 40 s duração máxima; completar até o prazo inclusive dá sucesso se run ativa e torre viva; caso contrário falha. Sortear exatamente um resultado uma vez: 50% 10 Ashes, 30% 5 Hero Souls, 20% contrato por tabela de tier da profundidade em Roguelike Cards. Sem relíquias, XP/drop adicional, custo de moeda, nova confirmação/modal ou perda de progresso. Se contrato não puder materializar imediatamente, reutilizar fila temporária P08.4, preservando identidade sorteada, prioridade sobre opcionais, nível 1/XP 0, passivas atuais, busca a cada 1 s ativo e descarte terminal sem compensação. Ampliar produtor da fila para recompensas legítimas de evento sem alterar regras de cap/colisão ou duplicar mecanismo; não presumir limite de quatro entradas exclusivo de baús de chefe. Recompensas de evento automáticas; Ashes no ledger e Soul Bar uma vez, Hero Souls no ledger terminal, escolhas normais se limiar atingido. Não iniciar nova carta depois do fim.

**Posição e cartas — fallback proposto:** usar busca limitada de posições válidas visíveis, acessíveis, com clearance real do objetivo e raio de interação quando aplicável, fora de exclusão da torre; reutilizar validadores existentes. Natural sem posição descarta tentativa. Antes da oferta, verificar elegibilidade e pré-validar/capturar posição candidata por carta de evento elegível sem iniciar o evento ou consumir RNG de recompensa; enquanto oferta/mira pausa a arena, preservar a candidata. Confirmar evento sem mira, revalidar fase/posição antes de consumir escolha; tentar busca limitada alternativa se candidata inválida. Se ainda impossível, manter crédito/limiar e opções válidas da mesma oferta, não consumir escolha nem iniciar evento fantasma. Para falha excepcional estrutural de opção oferecida, substituir somente IDs agora impossíveis (uma única reconstrução limitada, sem botão de reroll, mantendo IDs ainda válidos) pelo mesmo amostrador de cartas elegíveis, sem duplicatas; se não conseguir três opções legais, reportar erro de configuração/bloqueio, não entrar em loop, não descartar progresso. Este tratamento é exceção de integridade, não reroll disponível ao jogador; validar fixture para evitar softlock. Habilitar Cursed Altar/Forgotten Treasure apenas após testes do respectivo evento; categoria peso-base 5, distribuir entre cartas elegíveis sem viés de tamanho; 49/51 IDs habilitados. Goblin/Portal e suas cartas permanecem desabilitados.

**Feedback:** HUD lateral compacto compartilhado, EN/PT-BR, nome/ícone, objetivo, cronômetro, progresso, recompensa possível e indicação de posição; sucesso/falha sem modal. Assets oficiais se disponíveis conforme World Events Visual Assets; validar escala/pivot, não editar originais ou presumir publicação, fallback leve se ausentes. Sem geração de arte ou redesign do HUD. Validar natural/carta, chance/janela/intervalo, bloqueio, posição e fallback, cap do altar, cancelamento, abertura cumulativa e loot mutuamente exclusivo, contrato/tier/fila, XP/ledger/Soul Bar, derrota simultânea e isolamento Lab. Testes dirigidos por fixture/tempo acelerado, sem benchmark extensivo nesta entrega; frequência natural e balanceamento ainda hipóteses. P10.2 exige aceite e parâmetros de trajeto/pausas/saída do goblin e cadência/pool do portal. Sem migração real.


## 11. P10.1 — Validação funcional (13/12/2026)

Conforme resumo do Codex, World Event Director, Cursed Altar e Forgotten Treasure integrados às origens naturais, cartas e Hero Lab no playtest isolado; 49 cartas funcionais. Testes direcionados aprovados para pausa, cancelamento, limites de spawn, abertura cumulativa, recompensas únicas, fila de contratos e Soul Bar; posição inválida preserva crédito e demais opções válidas. HUD EN/PT-BR. Sprites oficiais pendentes de integração ao runtime, com marcadores provisórios. A produção gráfica registrada no documento de assets não equivale à sua integração em jogo. Parecer favorável ao aceite funcional, não à conclusão visual; verificar assets disponíveis e integrar/validar na entrega final P10.2 se autorizada. Não repetir testes já aprovados. Playtest: tools/playtest_p04.gd -- --locale=pt_BR, perfil descartável, Hero Lab → Cartas. Aceite P10.1 pendente; goblin/portal e suas cartas continuam no escopo planejado P10.2. Nenhuma migração real autorizada.


## 12. P10.1 — Aceite funcional e baseline operacional P10.2 (13/12/2026)

P10.1 aprovada funcionalmente pelo desenvolvedor. Sprites oficiais pendentes transferidos à P10.2. Somente P10.2 autorizada no playtest isolado. Parâmetros anteriores permanecem; valores novos abaixo são baseline configurável proposto para aceite ao enviar o prompt, não balanceamento final.

### Treasure Goblin

HP 12, MOVE SPD 65 px/s, máximo 30 s ativos, sem ataque. Entidade de evento própria, não espécie comum nem chefe; usar targeting/dano existentes de heróis e cartas ofensivas. Rota fixa pré-validada: início visível, dois pontos intermediários com parada de 2 s cada e saída em extremidade válida, indicação legível. Comprimento desejado 650–1.100 px, adaptável à geometria real, com tempo previsto incluindo paradas dentro de 30 s. Validar segmentos/clearance, exclusão da torre, obstáculos e acessibilidade; busca limitada de candidatos, fixar rota com RNG da instância, não iniciar sem percurso válido. Velocidade constante, sem reação à proximidade/HP, teleporte ou pathfinding global por frame. Se congestionado, aguardar ou reutilizar solução local existente sem estender prazo, ignorar colisões ou rerrolar rota. Validar interceptação real por herói reposicionado e IA autônoma. Fuga ao alcançar saída ou expirar, sem morte/XP/recursos. Morte registrada antes da fuga e até prazo inclusive, run ativa/torre viva, conclui uma vez; não aceitar morte após saída registrada. Derrota simultânea da torre tem precedência. 15 Ashes totais (nunca 15+1), 2 Hero Souls e 1 XP coletiva base com modificadores vigentes; ledger/Soul Bar existentes, sem relíquia ou drop adicional. Não introduzir fuga/status negativos no E11.

### Abyssal Portal

Não destrutível, 45 s ativos; grupos por Depth 6/8/10/12/15, pools L2–3/L4–5/L6–7/L8–9/L9–10. Seleção uniforme entre espécies oficiais elegíveis, lista de espécies fixada no início, sem reroll de vagas bloqueadas. Atributos fixos, identidade única de cada spawn vinculada à instância. Janelas t=3,6,9,...,30 s inclusive, máximo 3 por janela, aviso 1,5 s antes, parar emissões ao completar quantidade prevista. Reutilizar API Enemy Director/E11/E08.1 e posições do altar (anel inicial 64–112 px; distância segura mínima proposta 32 px de heróis além de colisões/validadores). Avisos correspondem às posições emitidas; revalidar, cancelar posição inválida. Cap/ocupação têm precedência, sem reservar capacidade das hordas ordinárias. Vagas bloqueadas aguardam próximas janelas até t=30 inclusive, no máximo três por janela incluindo retries; sem rajada acumulada, reroll, dívida após prazo ou alteração do orçamento ordinário. Após última janela manter prazo normal, mas se grupo incompleto jamais conceder sucesso parcial. HUD gerados/total e eliminados/total; contar somente IDs da instância. Sucesso apenas todos previstos gerados e eliminados até t=45 inclusive, torre viva/run ativa: 5 Ashes adicionais e 5 Hero Souls uma vez. Cada comum rende 1 Ashes e 1 XP coletiva base normal, inclusive se permanecer após falha. Expiração/cancelamento encerra spawns, preserva comuns vivos, sem bônus. Sem minichefes/relíquias.

### Integração e gate

Reutilizar Director, fallback de cartas, elegibilidade, HUD, ledger e timers P10.1. Habilitar respectivas cartas após validação, 51 IDs, peso-base World Event 5, peso interno uniforme entre elegíveis, três opções distintas. Uma tentativa natural por Depth entre 60–120 s, chances 30/40/50/60/60%, um ativo, intervalo 30 s, bloqueio >=180 s, sem eventos em chefes/transições. Hordas continuam, pausa/cartas/mira congelam timers. Não alterar altar/baú, cap, economia ou jornada. Testar morte/fuga/timeout/interceptação, recompensa/XP, portal completo/incompleto, cap/ocupação/retry, baixas por identidade, cancelamento/terminal, cartas e isolamento Lab. Reutilizar evidências P10.1 e cobrir somente lacunas relevantes (janela/intervalo, natural/carta, loot/tier, derrota simultânea). Teste focal de custo de eventos com baseline existente se aplicável; não afirmar 500 comuns/60 FPS nem balanceamento natural por teste isolado. Taxa de sucesso/economia por minuto ainda pendentes de playtest amplo.

Integrar sprites oficiais dos quatro eventos efetivamente disponíveis no projeto ou pacote oficial, conforme World Events Visual Assets: 4/4/4/8 frames. PNG originais intactos, altura visual de referência 80/40/48/96 px ajustável, pivot no chão, espelhamento do goblin, estados e loop conforme documentação. Não impor FPS de VFX às animações de estado. Cadência visual independente da recompensa, pausa respeitada, sem alterar geometria de combate. Validar legibilidade/estados/transições. Se arquivos ausentes, manter marcador provisório e reportar evento/arquivo; não fabricar arte ou afirmar conclusão visual. Sem publicação pelo Codex. Sem migração real, P11 ou eventos adicionais.


## 13. P10.2 — Validação funcional integrada (13/12/2026)

Conforme resumo do Codex, quatro eventos compartilham o World Event Director, com 51 cartas funcionais no playtest isolado. Goblin: interceptação mediante reposicionamento e IA ativa, duas paradas, fuga, expiração e recompensa única validadas. Portal: cinco profundidades, cap e grupo incompleto sem bônus validados. Recuperação de ofertas inválidas, isolamento Hero Lab e regressões da P10.1 passaram. Quatro ícones oficiais integram HUD/cartas; folhas de animação dos quatro eventos indisponíveis, marcadores de arena provisórios verificados em PT-BR e EN. Playtest: tools/playtest_p04.gd -- --locale=pt_BR, perfil descartável, Hero Lab → Cartas. Parecer favorável ao aceite funcional da P10.2 e da P10, não à conclusão visual, mediante aceite explícito. A integração dos sprites depende do fornecimento dos PNG oficiais e validação visual posterior; não alterar mecânicas para compensar ausência de assets. Métricas quantitativas de desempenho e balanceamento de jornadas naturais não apresentadas neste resumo. P11 não autorizada; migração real bloqueada.


## 14. P10 — Aceite funcional integral (13/12/2026)

P10.2 e P10 aprovadas funcionalmente pelo desenvolvedor no playtest isolado: quatro eventos, 51 cartas e quatro ícones oficiais integrados. Quatro folhas de animação continuam pendentes de disponibilização, integração e validação em arena; aceite visual não concedido. Pendência exclusivamente visual não bloqueia P11 e não autoriza alteração das mecânicas. Desempenho quantitativo e balanceamento natural permanecem pendentes da validação apropriada. Migração real bloqueada.

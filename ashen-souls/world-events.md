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

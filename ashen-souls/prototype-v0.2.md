# Ashen Souls — Especificação funcional: ajustes finais do protótipo v0.2

> **12/12/2026 — Registro histórico do protótipo.** A visão 0.18 substitui pacotes, variantes de raridade, estrutura de maestrias e progressão por cristais. Ver [Master GDD](index.html) e [Roadmap](development-roadmap.md). Preservar baseline técnico compatível até migração.

> **Atualização 10/12/2026 — Santuário/UI:** [Sanctuary, UI & Recruitment 1.0](sanctuary-ui-recruitment.md) é a especificação normativa para a entrega U01–U04 autorizada: loja sempre visível, abas Maestrias e Coleção, inventário de pacotes, recrutamento dentro da arena e Batalhar explícito. Substitui preparação independente e navegação anterior. Preservar economia, matriz, saves, combate e pendências de balanceamento; A01–A03 são referência de fechamento anterior, não reiniciar nem assumir concluídas. Validar estado local.

> **Atualização de 10/12/2026 — Cristais:** [Crystal Drop & Collection System 1.1](crystal-system.html) é a especificação vigente de drop por nível, coleta e contabilização. Prevalece sobre regras anteriores conflitantes: exatamente um cristal por inimigo derrotado, com cor sorteada por nível; um colorido substitui o branco e nunca é adicional. O drop exclusivamente branco e o branco garantido mais extra são históricos. Os limiares e o escopo histórico de níveis não são ampliados por este update. O estado da implementação deve ser verificado no projeto local.

**Revisão 4 · 09/12/2026.** O usuário informou que o projeto chegou à etapa final do protótipo 0.2. Esta revisão substitui as regras conflitantes de economia, pools, raridade e árvore da revisão anterior. Não reiniciar o projeto. [HTML funcional completo](prototype-v0.2.html) · [Plano operacional atualizado](development-plan-v0.2.md) · [Master GDD](index.html). O HTML e este MD descrevem as mesmas regras; o MD sintetiza o pacote de ajustes vigente para leitura por IA. Estado local e decisões anteriores devem ser verificados no código/documentos.

## 1. Economia

Confirmado: novo jogador 5/5; toda run encerrada por vitória ou derrota restaura coins = max_coins uma única vez; nunca repor ao navegar. Teto desejado: 20. Sequência informada +2,+2,+3,+3,+4,+4,+5 soma +23, chegando a 28; conflito explícito. Não publicar essa cadeia como definitiva, não limitar silenciosamente os últimos nós nem cobrar por upgrade sem efeito. Alternativa recomendada para sete nós e teto 20: +2,+2,+2,+2,+2,+2,+3 (5→7→9→11→13→15→17→20). Aguardar escolha do usuário: teto 20 com sequência revisada ou teto 28 com sequência original. Implementar reposição e estrutura configurável independentemente da decisão; manter capacidade existente válida até a migração aprovada. Política de saldo ao aumentar capacidade no meio da visita ainda deve ser confirmada; proposta: preservar saldo atual e preencher até o novo máximo após a próxima run.

| ID proposto | Aumento informado | Capacidade sem teto |
| --- | --- | --- |
| coins_1 | +2 | 7 |
| coins_2 | +2 | 9 |
| coins_3 | +3 | 12 |
| coins_4 | +3 | 15 |
| coins_5 | +4 | 19 |
| coins_6 | +4 | 23 |
| coins_7 | +5 | 28 |

Preços mantidos Common 3, Rare 5, Epic 7. Cristais = maestria para melhorias; run_crystals separado, horda 20/50 e recompensa terminal única preservadas. Estoque inicial 2 Common, 0 Rare, 0 Epic. Renovação de estoque por run, sem renovação ao navegar: preservar política já aprovada no projeto; se não houver, confirmar. Reserva de pacote no inventário, abertura na arena antes de Batalhar, um herói por pacote e duplicatas independentes.

## 2. Pacotes — matriz obrigatória de elegibilidade

Tipo de pacote (Common/Rare/Epic) ≠ tier da classe (1–3) ≠ raridade do personagem (Common/Rare/Epic). Tier determina disponibilidade e atributos base da classe; raridade determina força de dano e vida dentro da classe. São 14 classes × 3 raridades = 42 variantes. Modificadores numéricos de raridade não informados nesta revisão; inspecionar valores existentes aprovados, preservar quando compatíveis ou apresentar proposta; não somar automaticamente a antiga tabela de HP/ATK por raridade à base por tier.

| Tier | Classes | Common Pack (3) | Rare Pack (5) | Epic Pack (7) |
| --- | --- | --- | --- | --- |
| 1 | Knight, Archer, Mage, Assassin | C/R/E | R/E | E |
| 2 | Guardian, Barbarian | C/R | C/R/E | R/E |
| 2 | Cleric, Firemage, Bard | — | C/R/E | R/E |
| 3 | Paladin, Druid | — | C/R | C/R/E |
| 3 | Lancer, Necromancer, Alchemist | — | — | C/R/E |

C = Common, R = Rare, E = Epic; — = indisponível. Common: 6 classes/16 variantes; Rare: 11/27; Epic: 14/29. Disponibilidade não representa chance. Validar allowlist de par (class_id, rarity) por pack_type antes de sortear; permitir apenas pares da matriz, mesmo após upgrades. Ex.: Common jamais Alchemist ou T3, Guardian Epic proibido; Rare Paladin Epic proibido; Epic Knight C/R proibido. Verificar todos os pares permitidos/proibidos, seeds e pesos, zero peso e fronteiras.

O upgrade de chance atua sobre o tier elegível, não sobre a raridade da unidade, e jamais altera a matriz de classe + raridade. Common só admite T1/T2; Rare admite T1/T2/T3 (T3 apenas Paladin/Druid C/R); Epic admite T1/T2/T3 (T1 apenas E). Os pesos base não foram fornecidos. Inspecionar configuração existente, apresentar proposta de distribuição e confirmar se +5%/+10% significa pontos percentuais ou aumento relativo, se os nós acumulam ou substituem, e como redistribuir peso dos tiers inferiores. Recomenda-se +5 e +10 pontos percentuais cumulativos (+15 p.p.) transferidos dos tiers inferiores para o maior tier elegível com limite de 100%, mas não é regra aprovada. Renormalizar sem pesos negativos; nunca criar classe/raridade proibida, mesmo com todos os upgrades. Não usar a antiga fixture Common 85/14/1 (T3 proibido) nem sorteio irrestrito. A matriz é disponibilidade, não probabilidade.

## 3. Mastery Tree — expansão

Árvore ampla, com viewport de tela grande e canvas de mundo maior que a janela; usar a referência Booster Pack Heroes como inspiração de navegação e organização, não copiar arte. Nós quadrados/ícones, conexões visíveis e ramificações espaciais, grupos Loja (duas cadeias), Torre, Heróis, Gameplay e Pacotes; não uma lista vertical ou painel central estreito. Arrastar o fundo para deslocar a câmera nos dois eixos; não comprar ao arrastar. Aba Maestrias no Santuário, recursos e abas fixos; limites de pan/zoom, centralização, distinção clique/drag, seleção, tooltip/painel de detalhes e confirmação de compra. Usar tema e assets existentes. Proposta de topologia: raiz e ramos conectados; moedas e ofertas em cadeias na ordem indicada; torre/heróis em sub-ramos independentes; cooldown em cadeia de 4; um ramo de dois nós de sorte para cada pacote, condicionados à disponibilidade do respectivo tipo. Custos, dependências exatas e magnitudes de torre são pendentes; não assumir valores antigos. Remover Maestria I (mastery_gain) da UI, catálogo e aplicação de efeitos; não aumentar recompensa. Revisar saves anteriores e IDs antigos sem apagar progresso; apresentar migração/refund/compensação antes de aplicar se houver nós comprados incompatíveis. Substituir catálogo antigo pelos novos ramos, sem duplicar efeitos.

### 3.1 Capacidade de moedas
Sete posições planejadas; valores originais e alternativa na seção 1. Não habilitar cadeia definitiva até resolver teto.

### 3.2 Ofertas disponíveis na loja
Sequência confirmada pelo usuário, partindo de 2 Common / 0 Rare / 0 Epic:
| ID proposto | Efeito | Common | Rare | Epic |
| --- | --- | --- | --- | --- |
| offer_1 | +1 Rare | 2 | 1 | 0 |
| offer_2 | +1 Common | 3 | 1 | 0 |
| offer_3 | +1 Rare | 3 | 2 | 0 |
| offer_4 | +1 Epic | 3 | 2 | 1 |
| offer_5 | +1 Rare | 3 | 3 | 1 |
| offer_6 | +1 Common | 4 | 3 | 1 |
| offer_7 | +1 Rare | 4 | 4 | 1 |
| offer_8 | +1 Epic | 4 | 4 | 2 |

Resultado máximo: 4 Common / 4 Rare / 2 Epic (10 ofertas). Primeiro nó Rare/Epic desbloqueia o tipo; demais adicionam slots, não pacotes grátis. Uma compra por oferta disponível e saldo suficiente. A cadeia de ofertas é proposta de topologia na ordem indicada; confirmar dependências adicionais.

### 3.3 Torre, heróis, gameplay e pacotes
| Grupo | ID proposto | Melhoria | Efeito |
| --- | --- | --- | --- |
| Torre | tower_atk | Dano da torre | Aumentar ATK; quantidade a definir |
| Torre | tower_atk_spd | Cadência da torre | Aumentar ATK SPD; quantidade a definir |
| Torre | tower_hp | Vida da torre | Aumentar HP; quantidade a definir |
| Heróis | heroes_reach | Alcance global | +1 ponto de ATK REACH |
| Heróis | heroes_atk | Dano global | +1 ATK |
| Heróis | heroes_move | Movimento global | +1 ponto de MOVE SPD |
| Heróis | heroes_projectile_speed | Velocidade de projéteis | +1 ponto de PROJECTILE SPD; apenas projéteis |
| Heróis | heroes_hp | Vida global | +1 HP |
| Gameplay | drag_1 | Reposicionamento 1 | −0,3 s; 4,7 s com cadeia cumulativa |
| Gameplay | drag_2 | Reposicionamento 2 | −0,3 s; 4,4 s com cadeia cumulativa |
| Gameplay | drag_3 | Reposicionamento 3 | −0,3 s; 4,1 s com cadeia cumulativa |
| Gameplay | drag_4 | Reposicionamento 4 | −0,3 s; 3,8 s com cadeia cumulativa |
| Pacotes | common_tier_5 | Common: sorte de tier +5% | Aumentar chance de tier superior em 5%; interpretação e redistribuição pendentes |
| Pacotes | common_tier_10 | Common: sorte de tier +10% | Aumentar chance de tier superior em 10%; interpretação e redistribuição pendentes |
| Pacotes | rare_tier_5 | Rare: sorte de tier +5% | Aumentar chance de tier superior em 5%; interpretação e redistribuição pendentes |
| Pacotes | rare_tier_10 | Rare: sorte de tier +10% | Aumentar chance de tier superior em 10%; interpretação e redistribuição pendentes |
| Pacotes | epic_tier_5 | Epic: sorte de tier +5% | Aumentar chance de tier superior em 5%; interpretação e redistribuição pendentes |
| Pacotes | epic_tier_10 | Epic: sorte de tier +10% | Aumentar chance de tier superior em 10%; interpretação e redistribuição pendentes |

Total de posições de melhorias pedidas: 33 (7 capacidade, 8 ofertas, 3 torre, 5 heróis, 4 cooldown, 6 sorte de tier), sem contar raiz; 33 é quantidade planejada, não promessa de que todos podem ser comprados antes das decisões pendentes. Valores +1 de HP/ATK são unidades diretas; alcance, movimento e projétil +1 ponto convertido pela regra de atributos existente ou aprovada, não automaticamente +1 px/s. Aplicar velocidade de projétil apenas a ataques com projétil; melee não é afetado. Quatro nós de cooldown −0,3s cada: 5,0 → 4,7 → 4,4 → 4,1 → 3,8 s, se base de 5s preservada. Custos em cristais, valores de torre, dependências e fórmulas de atributos a confirmar; nenhum nó sem efeito definido comprável.

## 4. Próximos passos e aceite

A01 — Corrigir economia e pools; demonstrar restauração vitória/derrota e teste de matriz completo; apresentar decisões de pesos/raridade/teto. A02 — Expandir interface da árvore e catálogo, integrar efeitos aprovados e migração segura; mostrar navegação, compra, slots, atributos, cooldown e chance. A03 — Regressão, balanceamento e build Windows v0.2.0. Cada bloco tem autorização separada; apresentar tarefas pendentes e recomendar próxima ação, sem avançar automaticamente. Consulte plano operacional para critérios e testes.

Preservar tema atual, sprites estáticos, combate, regras v0.2 não alteradas e progresso local. Não adicionar habilidades/animações, não alterar Studio, não fazer commit/push ou gastar créditos sem autorização. Não declarar conclusão antes de teste visual, regressão, decisões materiais resolvidas e aceite do usuário.

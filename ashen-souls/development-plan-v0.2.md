# Ashen Souls — Plano operacional v0.2 · revisão de fechamento

> **12/12/2026 — Plano histórico de fechamento do protótipo.** A visão de produto 0.18 e o [novo roadmap](development-roadmap.md) prevalecem sobre pacotes, raridade, cristal como progressão exclusiva e maestrias individuais na árvore. Não executar novamente etapas antigas nem usar suas regras conflitantes para novos sistemas.

> **Atualização 10/12/2026 — Santuário/UI:** [Sanctuary, UI & Recruitment 1.0](sanctuary-ui-recruitment.md) é a especificação normativa para a entrega U01–U04 autorizada: loja sempre visível, abas Maestrias e Coleção, inventário de pacotes, recrutamento dentro da arena e Batalhar explícito. Substitui preparação independente e navegação anterior. Preservar economia, matriz, saves, combate e pendências de balanceamento; A01–A03 são referência de fechamento anterior, não reiniciar nem assumir concluídas. Validar estado local.

> **Atualização de 10/12/2026 — Cristais:** [Crystal Drop & Collection System 1.1](crystal-system.html) é a especificação vigente de drop por nível, coleta e contabilização. Prevalece sobre regras anteriores conflitantes: exatamente um cristal por inimigo derrotado, com cor sorteada por nível; um colorido substitui o branco e nunca é adicional. O drop exclusivamente branco e o branco garantido mais extra são históricos. Os limiares e o escopo histórico de níveis não são ampliados por este update. O estado da implementação deve ser verificado no projeto local.

**Revisão 2 — 09/12/2026.** O usuário informou que chegamos à etapa final da v0.2. Não reiniciar o projeto, a interface ou etapas já realizadas. Verificar código, documentação, Git e testes locais para confirmar o estado. Esta revisão substitui a ordem anterior de execução: inserir A01–A03 antes do aceite de B04. Histórico da revisão anterior preservado no Git.

## 1. Fontes de verdade
- [Ajustes finais v0.2 (Markdown)](prototype-v0.2.md): regras atuais, matriz de elegibilidade, catálogo e decisões pendentes.
- [Especificação completa v0.2](prototype-v0.2.html): requisitos não alterados, assets, critérios V02-01–12.
- [Master GDD](index.html): visão final, não autoriza expansão de escopo.
- [Plano v0.1](development-plan.md) e [Prototype v0.1](prototype.html): histórico e regras não substituídas.
- [Studio](https://github.com/patrck-dev/studio), [contexto](https://github.com/patrck-dev/manual-gamedev-studio/blob/main/CONTEXTO.md): ferramentas e políticas.

Últimas decisões explícitas do usuário prevalecem. Este plano rege a ordem e a autorização. O MD e HTML funcional da v0.2 devem ser lidos juntos. Não transformar hipóteses em regras aprovadas. Workspace exclusivo Ashen Souls, esperado em C:/GameDev/projects/ashen-souls. Não alterar Studio/Lab.

## 2. Contrato de autonomia
Preservar o fluxo acordado: autonomia técnica dentro da entrega autorizada, sem pedir aprovação por microtarefa. Antes de executar, recuperar AGENTS.md, README.md, GAME_DESIGN.md, TASKS.md, DECISIONS.md e CONTEXT.md locais, Git, estado real, saves e decisões aprovadas. Informar escopo, impacto, dependências e decisões. Enviar atualizações em pontos relevantes. Parar diante de decisão material ou fim da entrega; trabalho independente já autorizado pode continuar. Nunca avançar à entrega seguinte sem escolha explícita do usuário. Não reinstalar, refatorar sem necessidade, gastar créditos, modificar permissões, apagar dados, criar commit/push sem autorização. Downloads gratuitos de assets com licença comercial continuam autorizados; preservar originais/licenças, usar inventário existente. Agente principal por padrão, no máximo um subagente se útil. Até duas tentativas automáticas por problema técnico. Comunicar em PT-BR.

## 3. Estado e próximos blocos
| Entrega | Estado de referência | Próxima ação |
| --- | --- | --- |
| B01 — Interface/assets | Avançado segundo usuário; verificar | Preservar tema/arte existente |
| B02 — Loja/heróis/pacotes | Avançado; revisar | Corrigir economia e sorteio em A01 |
| B03 — Árvore | Avançado; revisar | Expandir e integrar em A02 |
| B04 — Integração/build | Etapa final, não aceita ainda | Retomar fechamento em A03 |
| A01 — Economia e pools | Pendente; primeira entrega autorizável | Reposição, allowlist, regressão e decisões |
| A02 — Expansão da árvore | Pendente | Pan, catálogo, efeitos e migração |
| A03 — Regressão e conclusão | Pendente | Playtest, balanceamento, Windows e aceite |

## 4. A01 — Economia e pools de pacotes
**Objetivo:** corrigir as regras existentes sem reconstruir UI ou combate.
- Auditar estado atual da economia, término de run, pack definitions, sorteio, atributos e save. Registrar baseline e divergências.
- Novo jogo inicia 5/5. Em vitória ou derrota, repor uma vez ao máximo adquirido. Não repor ao navegar entre telas. Preservar maestria separada, limiares 20/50, recompensa idempotente, preços 3/5/7, reserva e abertura.
- Implementar allowlist explícita de pares classe/raridade para cada tipo, conforme tabela a seguir. Validar entrada e resultado, sem fallback a todos os heróis. Corrigir caminhos de compra, abertura, sorteio e testes. Manter classe/tier/raridade separados. Raridade afeta HP/ATK; verificar fórmula existente aprovada, não inventar outra.
| Tier | Classes | Common Pack (3) | Rare Pack (5) | Epic Pack (7) |
| --- | --- | --- | --- | --- |
| 1 | Knight, Archer, Mage, Assassin | C/R/E | R/E | E |
| 2 | Guardian, Barbarian | C/R | C/R/E | R/E |
| 2 | Cleric, Firemage, Bard | — | C/R/E | R/E |
| 3 | Paladin, Druid | — | C/R | C/R/E |
| 3 | Lancer, Necromancer, Alchemist | — | — | C/R/E |
C/R/E = Common/Rare/Epic; — = indisponível. Cardinalidades 6/16, 11/27, 14/29. Common jamais T3, Rare jamais Alchemist, Epic T1 somente Epic. Não usar antiga fixture inválida. Usar pesos existentes somente se compatíveis e aprovados; fixtures isoladas para testes enquanto pesos não resolvidos.
- Apresentar ao usuário conflito de capacidade: 5 + (2+2+3+3+4+4+5) = 28, não 20. Recomendar sete nós +2,+2,+2,+2,+2,+2,+3 = 20, ou manter valores originais e teto 28. Não aplicar definitivamente a cadeia até decisão. Estrutura configurável pode ser preparada.
- Apresentar pesos atuais, proposta de pesos e regra dos upgrades +5%/+10% por tipo. Recomendar pontos percentuais cumulativos e redistribuição do menor tier ao maior elegível; não implementar efeitos definitivos sem decisão. Verificar raridade e fórmulas existentes, política de saldo após aumento de capacidade.
**Aceite A01:** testes de vitória/derrota, 5/5 inicial e reposição ao máximo adquirido, navegação sem reposição, idempotência, todas as 42 variantes verificadas contra a matriz por tipo, ausência de pares proibidos, amostragem por seed e teste de pesos. Confirmar que Common nunca sorteia Alchemist. Se pesos incompatíveis, demonstrar com fixture declarada e reportar bloqueio do sorteio definitivo. Mostrar resultado e perguntar decisões pendentes agrupadas; listar A02/A03 e aguardar autorização.

## 5. A02 — Árvore ampliada e progressão
**Objetivo:** substituir árvore pequena por canvas amplo navegável e catálogo de 33 posições planejadas, sem forçar decisões indefinidas.
- Reutilizar tema atual. Tela ampla, pan por arraste em dois eixos, nós conectados e regiões, câmera/canvas com limites; recursos e voltar fixos. Separar clique de drag; seleção não compra. Ícones existentes/gratuitos ou quadrados; zoom opcional. Referência visual do usuário: árvore de Booster Pack Heroes, sem copiar assets.
- Organizar cinco grupos: Loja (capacidade e ofertas), Torre, Heróis globais, Gameplay, Pacotes. Propor topologia com cadeias indicadas, custos em maestria, requisitos, ícones e efeitos. Confirmar valores e dependências materiais antes de ativar.
- Sete nós de capacidade: sequência original e conflito na especificação; implementar somente a sequência aprovada. O aumento de saldo imediato requer decisão.
- Oito ofertas na ordem: Rare, Common, Rare, Epic, Rare, Common, Rare, Epic. Inicial 2/0/0, final 4/4/2. Primeiro Rare/Epic desbloqueia tipo. Adicionar slots pagos, não pacotes grátis.
- Torre: dano, cadência, HP; valores e custos a aprovar.
- Heróis: alcance +1, dano +1, movimento +1, velocidade de projétil +1, HP +1 globais. HP/ATK unidades diretas; demais pontos convertidos segundo regra aprovada, projéteis apenas quando aplicável.
- Gameplay: quatro upgrades de cooldown −0,3s; base 5s → 4,7 → 4,4 → 4,1 → 3,8. Evitar erro de float na UI.
- Pacotes: dois upgrades +5%/+10% de chance de tier superior por tipo; nenhum altera allowlist; pesos/semântica conforme decisão A01. Nunca comprar nó de efeito indefinido.
- Remover Maestria I de catálogo, efeitos e UI. Inspecionar upgrades antigos e save; preservar progresso, propor migração/compensação para nós incompatíveis comprados, não apagar ou reembolsar silenciosamente. Aplicar efeitos uma única vez a partir de base + IDs adquiridos. Melhorias de combate na próxima run; efeitos de loja conforme política aprovada.
**Checkpoint:** antes de consolidar catálogo/efeitos, apresentar tabela de custos e valores pendentes, topologia e tratamento de saves; executar trabalho estrutural independente autorizado. Após autorização, implementar catálogo e testar.
**Aceite A02:** pan, clique/drag, legibilidade em janela/fullscreen; ofertas 4/4/2; capacidade conforme decisão; 5 upgrades globais funcionais; torre com 3 efeitos acordados; cooldown 3,8s; upgrades de chance com pesos válidos e zero pares proibidos; Maestria I removida; saldo/compra/pré-requisito idempotentes; save/load/migração conforme decisão; sem bugs de input. Testar cada ramo e integração com próxima run. Apresentar relatório e aguardar A03.

## 6. A03 — Integração, regressão e conclusão v0.2
- Validar todos V02-01–12 da especificação HTML com novas regras, além de A01/A02. Preservar combate, sprites estáticos, translação/flip, torre, IA, drag, horda 20/50, boss único, vitória/derrota e reset. Não criar níveis 4–10/animações/habilidades.
- Realizar ciclo completo: novo jogo → compra → abertura → run → resultado/maestria → reposição → upgrade → nova run. Vitória e derrota com seed controlada. Testar loja expandida, sorteio de cada pacote, chance antes/depois de upgrades e árvore por mouse real.
- Medir pacing, primeira run, moeda/capacidade, tempo de desbloqueios, distribuição por tier e raridade, sobrevivência. Propor ajustes com evidência; aplicar somente autorizados. Não alterar preços ou matriz por iniciativa própria.
- Executar validação do projeto/Studio, preservar GODOT_SMOKE_OK após inicialização real sob --studio-validate. Headless não substitui playtest visual. Se não puder verificar mouse/build local, relatar e solicitar teste manual. Exportar Windows x64 0.2.0 com pipeline existente e destino novo, smoke test (exemplo: python -B tools/build.py ../projects/ashen-souls --version 0.2.0 --mode release --zip --smoke, a conferir). Sem publicação/commit/push sem autorização.
**Definição de pronto:** todos os ajustes implementados e testados, decisões críticas resolvidas, V02-01–12 e novos critérios verificados, sem regressão crítica, build Windows jogável e aceite explícito do usuário. Não declarar pronto só por compilar.

## 7. Decisões a solicitar no momento adequado
| ID | Decisão | Status |
| --- | --- | --- |
| D-A1 | Teto de moeda 20 vs 28 | Pendente; alternativa sete nós +2,+2,+2,+2,+2,+2,+3 |
| D-A2 | Pesos base e significado +5/+10% (p.p./relativo, acúmulo e redistribuição) | Pendente; elegibilidade confirmada |
| D-A3 | Modificadores de HP/ATK por raridade | Inspecionar aprovação existente; se ausente, propor |
| D-A4 | Saldo/estoque ao aumentar capacidade ou desbloquear oferta durante visita | Verificar regras existentes; confirmar lacunas |
| D-A5 | Custos, valores de torre, conversão de alcance/movimento/projétil e topologia | Pendente onde não aprovado |
| D-A6 | Migração de nós antigos e Maestria I | Inspecionar saves, apresentar política segura |
Não reabrir decisões anteriores válidas; resolver apenas lacunas/contradições. Não bloquear tarefas independentes já autorizadas.

## 8. Continuidade e relatório obrigatório
Atualizar TASKS.md, DECISIONS.md, CONTEXT.md locais (ou equivalentes), inventário/licenças se pertinente. Registrar IDs A01–A03, decisões, evidência e estado: pendente, autorizado, em andamento, bloqueado, em revisão, aceito. Não marcar aceito sem usuário.
Ao terminar cada entrega ou bloqueio, apresentar:
- Entrega autorizada e estado.
- Alterações e arquivos principais; como testar no Godot.
- Testes, comandos, seeds, resultados e o que não foi verificado.
- Decisões, hipóteses, bloqueios e limitações.
- Estado de B01–B04 e A01–A03, todas as tarefas pendentes, dependências e próxima ação recomendada.
- Ação exata aguardando autorização.
Parar após o relatório. Não avançar para outro bloco sozinho.

## 9. Prompt de continuidade
Enviar no projeto Ashen Souls, não Ambiente. Ler specification HTML e MD e este plano; inspecionar estado local; executar exclusivamente A01 — economia e pools. Não reiniciar etapas anteriores. Corrigir reposição e matriz confirmadas, testar e apresentar decisões D-A1–D-A4. Não implementar árvore A02 nem concluir build A03 sem autorização. Informar andamento e entregar relatório com pendências. Preservar jogo existente e documentação. 

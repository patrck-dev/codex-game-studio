# Ashen Souls — Plano operacional de desenvolvimento v0.2

**Revisão:** 1 · 09/12/2026  
**Objetivo:** concluir o protótipo 0.2 com uma build Windows x64 jogável, identidade visual de PC, loja, economia, 14 heróis, pacotes e Mastery Tree.  
**Estado inicial:** planejamento aprovado; execução e estado local a verificar pelo Codex. O usuário informou que a v0.1 está próxima da conclusão e que os sprites dos 14 heróis já estão no projeto. Não presumir que tarefas estejam concluídas sem evidência.  
**Workspace:** projeto exclusivo Ashen Souls, esperado em `C:/GameDev/projects/ashen-souls`; verificar o caminho real.

## 1. Fontes de verdade

| Documento | Responsabilidade |
|---|---|
| [Prototype 0.2 — especificação funcional](https://codex-game-studio.vercel.app/ashen-souls/prototype-v0.2.html) ([GitHub](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/prototype-v0.2.html)) | Regras, números, assets, hipóteses, critérios V02-01–V02-12. Ler integralmente antes de implementar. |
| Este plano | Ordem operacional, autorização de entregas, dependências, controle de progresso e definição de conclusão. Agrupa os seis marcos do HTML em quatro blocos, sem mudar requisitos. |
| [Master GDD](https://codex-game-studio.vercel.app/ashen-souls/) | Visão do jogo final; não autoriza funcionalidades fora do protótipo. |
| [Prototype v0.1](https://codex-game-studio.vercel.app/ashen-souls/prototype.html) e [plano v0.1](development-plan.md) | Regras anteriores não substituídas e histórico. |
| [Studio](https://github.com/patrck-dev/studio) e [CONTEXTO.md](https://github.com/patrck-dev/manual-gamedev-studio/blob/main/CONTEXTO.md) | Infraestrutura, ferramentas, políticas e validações existentes. |

As decisões mais recentes e explícitas do usuário prevalecem. Se houver conflito funcional, usar a especificação v0.2; se houver conflito de cadência/autonomia, usar este plano operacional. Não transformar hipóteses do HTML em regras aprovadas. Caso alguma fonte não esteja acessível, tentar o GitHub ou cópia local autorizada; informar a lacuna e não inventar requisitos.

## 2. Contrato de trabalho e autonomia (obrigatório)

O usuário é responsável por direção criativa, escolhas de produto, aceite e autorização da próxima entrega. O Codex atua como Game Director técnico, com autonomia de implementação **somente dentro da entrega explicitamente autorizada**.

### Ciclo de execução

1. No começo da sessão, recuperar documentação local, estado Git, progresso, decisões e escopo autorizado. Verificar o que já existe antes de criar ou refatorar.
2. Informar brevemente o objetivo, tarefas agrupadas, arquivos/sistemas afetados, dependências e decisões que precisam do usuário. Se a entrega já foi autorizada e as regras estiverem claras, executar sem pedir confirmação redundante.
3. Implementar o conjunto coerente de tarefas autorizado, incluindo correções técnicas e testes pertinentes. Não pedir aprovação para cada arquivo, nó, classe, função ou comando local seguro.
4. Durante trabalho substancial, enviar atualizações concisas ao concluir uma frente relevante, identificar mudança de escopo, risco, bloqueio ou necessidade de decisão. Não esperar o final para informar um problema crítico.
5. Parar em um ponto funcional verificável ao atingir o limite autorizado, um checkpoint obrigatório ou uma decisão impeditiva. Se parte da entrega estiver bloqueada, concluir somente trabalho independente já autorizado e informar o que ficou bloqueado. Não avançar automaticamente para outra entrega.
6. Validar, atualizar documentos locais, apresentar o relatório e listar **todas as entregas pendentes**, suas dependências e decisões abertas. Recomendar uma próxima ação concreta, sem executá-la.
7. Aguardar a escolha explícita do usuário. A autorização de uma entrega não autoriza as seguintes. A aprovação de uma alternativa visual ou hipótese não implica autorização automática do próximo bloco, salvo se o usuário disser expressamente para continuar.

### Limites

- Não pedir autorização para decisões técnicas reversíveis dentro do escopo, mas registrar decisões relevantes.
- Pedir decisão quando houver mudança de produto, identidade visual, regra de moeda/estoque, probabilidades, raridade, conversão de atributos, upgrades, persistência, resolução com impacto no gameplay ou desvio substancial do plano.
- Hipóteses podem ser usadas como fixtures isoladas e claramente marcadas para testes, quando pertinente ao escopo autorizado. Não consolidá-las silenciosamente nem apresentá-las como balanceamento definitivo.
- Sem instalação de ferramentas, compras, serviços pagos, geração PixelLab, mudanças de sandbox/permissões, ações destrutivas, commits ou push sem autorização explícita. Downloads gratuitos elegíveis estão autorizados (seção 4).
- Usar um agente principal por padrão; no máximo um subagente por vez quando houver benefício real. Se descoberta/delegação não funcionar, ler instruções explicitamente e executar diretamente.
- Até duas tentativas automáticas de correção do mesmo problema técnico; depois reavaliar e relatar. Não repetir testes integrais do Studio sem motivo.
- Não criar tarefa nova apenas para prolongar infraestrutura; não trabalhar em Ambiente, Studio ou Lab, salvo autorização específica.
- Comunicar em português brasileiro. Não alegar execução, testes, economia de franquia, delegação ou aprovação que não ocorreram.

## 3. Roadmap consolidado e estado de referência

Quatro blocos de entrega. As tarefas internas são uma lista de implementação, **não microetapas que exigem aprovação individual**. Checkpoints existem apenas quando há decisão material ou uma fronteira de entrega. As ordens e dependências abaixo são recomendações; o usuário escolhe a próxima ação viável.

| ID | Bloco | Marcos originais do HTML | Dependência | Estado inicial |
|---|---|---|---|---|
| B01 | Identidade visual e assets | 0.2.1 | Auditoria do projeto | Pendente / verificar localmente |
| B02 | Loja, economia, heróis e pacotes | 0.2.2, 0.2.3, 0.2.4 | Direção visual aprovada; decisões funcionais pertinentes | Pendente |
| B03 | Mastery Tree e progressão | 0.2.5 | Economia, ofertas e atributos estáveis; nós aprovados | Pendente |
| B04 | Integração, refinamento e conclusão | 0.2.6 | B01–B03 aceitos; decisões críticas resolvidas | Pendente |

**B01 é a primeira entrega autorizada pelo prompt inicial somente até apresentação das duas alternativas visuais.** A escolha do tema e sua aplicação às telas reais constituem checkpoint dentro do próprio bloco, não um novo bloco. B02 possui uma revisão natural da loja antes da implementação dos heróis e pools; ver seção 6. Não avançar sozinho.

## 4. Política de assets (vale para todos os blocos)

O usuário autorizou baixar, extrair, selecionar, recortar, adaptar tecnicamente e incorporar assets gratuitos com licença compatível com uso e distribuição comercial. Não é necessária autorização individual por download gratuito elegível. Respeitar permissões de rede: solicitar a autorização normal se o ambiente exigir; não contornar restrições.

- Os sprites dos 14 heróis já foram colocados no projeto pelo usuário. Inventariar primeiro; localizar e associar aos IDs de classe, verificar transparência, dimensão, orientação e duplicatas. Preservar originais e não gerar substitutos.
- Reutilizar assets existentes de inimigos e torre. Faltam sprites de pacotes, moeda e ícones da árvore: pesquisar alternativas gratuitas adequadas. Se indisponíveis ou incompatíveis, placeholders substituíveis e lacuna registrada, sem bloquear gameplay.
- Priorizar [Fantasy UI Borders](https://kenney.nl/assets/fantasy-ui-borders), [Pixel UI Pack](https://kenney.nl/assets/pixel-ui-pack), [Cursor Pixel Pack](https://kenney.nl/assets/cursor-pixel-pack) e [Roguelike/RPG Pack](https://kenney.nl/assets/roguelike-rpg-pack). Alternativas: [Gilded Night](https://lebez.itch.io/gilded-night-ui-free), [Classic Dark Fantasy RPG UI Kit](https://amompharetus.itch.io/classic-dark-fantasy-rpg-ui-kit), [Pixemith](https://arslaneren-dev.itch.io/pixemith-fantasy-asset-pack). Verificar licença na origem e no arquivo; avaliar consistência e eventual IA declarada. Não incorporar licenças incertas ou restritas a uso pessoal.
- Downloads de arquivos de dados em diretório temporário controlado; verificar tipo, integridade e caminhos de extração. Não executar instaladores, scripts de terceiros, criar contas ou aceitar cobrança. Se link falhar ou download exigir ação do usuário, registrar URL e procedimento.
- Preservar originais em `assets/source/`, com `.gdignore`; usar somente derivados necessários em `assets/runtime/`. UI em subpastas adequadas de ui (fornecedor, packs, currency, mastery); seguir estrutura real do projeto. Não copiar kits inteiros para runtime.
- Registrar origem, autor, licença, data, arquivos usados, derivados e modificações em `docs/THIRD_PARTY_ASSETS.md` ou inventário equivalente já existente. Guardar arquivos de licença e cumprir atribuições, inclusive fontes.
- Avaliar nearest neighbor, escala nativa, transparência, margens 9-slice, cursor/hotspot, leitura a tamanho de jogo e coerência de paleta. Não misturar kits indiscriminadamente.

## 5. B01 — Identidade visual e assets

**Objetivo:** estabelecer uma identidade dark medieval pixel art adequada a PC, usando recursos gratuitos, e preparar componentes reutilizáveis para os demais blocos.

### Tarefas agrupadas

- B01-A — Auditoria: verificar versão/branch, alterações locais, cenas de menu/preparação/arena/resultados, tema, viewport e escala atuais. Fazer inventário dos 14 heróis, inimigos, torre e UI existentes. Registrar baseline de testes pertinentes à v0.1.
- B01-B — Assets: baixar e validar kits elegíveis conforme seção 4; selecionar painéis, molduras, botões, fontes e cursores. Buscar pacote/moeda/ícones; documentar faltantes. Não gerar arte nem mudar gameplay.
- B01-C — Design System: criar Theme compartilhável, StyleBoxTexture/9-slice, Containers/Anchors, cursor pixel art, tooltips, tipografia e estados normal/hover/pressed/disabled/focus. Usar mãos apenas em ações interativas, cursor de arraste quando adequado. Layout principal amplo, meta proposta de 85–95% da área útil; preservar proporção e pixels nítidos.
- B01-D — Duas alternativas: cena isolada com mesmo conteúdo e dimensões comparáveis, demonstrando loja, ofertas, indicadores, botões, cursor e painel de preparação. Explorar diferenças visuais reais, não apenas trocar uma cor. Não substituir telas reais antes do aceite.
- B01-E — Após aprovação explícita da direção e autorização da integração, consolidar o tema escolhido e componentes para reutilização no B02/B03. Aplicar apenas às telas já autorizadas, deixando a integração global para B04.

**Checkpoint obrigatório:** após B01-A–D, mostrar alternativas (capturas/preview, instrução de abertura no Godot e limitações), indicar assets/licenças e recomendar uma opção. O usuário escolhe o tema e autoriza a aplicação ou solicita ajustes. Não implementar economia/loja funcional nessa entrega inicial.

**Aceite B01:** duas alternativas comparáveis; direção aprovada; tema reutilizável pronto; fontes e licenças registradas; sprites existentes inventariados; cursor, hover, press, disabled, focus demonstrados; layout amplo, legível em 1280×720, fullscreen e redimensionamento (ou resolução real equivalente); não alterar gameplay nem viewport sem avaliação e autorização. A cobertura de V02-01 na loja real será completada em B02/B04.

**Testes:** validar importação/headless com ferramenta existente; checagem visual na janela e mouse real (se não disponível ao Codex, pedir validação ao usuário e registrar como pendente). Não alegar playtest visual não realizado.

## 6. B02 — Loja, economia, heróis e pacotes

**Objetivo:** entregar um ciclo de aquisição e abertura de pacotes pago com moedas, integrado à run existente, com 14 classes e sorteios configuráveis.

Este é o maior bloco. Para evitar uma alteração extensa sem revisão, possui duas entregas naturais: **B02-A (loja/economia)** e **B02-B (heróis/pacotes)**. O padrão é apresentar B02-A e aguardar o usuário autorizar B02-B; o usuário pode autorizar ambos expressamente se todas as decisões necessárias estiverem claras. Mesmo nesse caso, informar o resultado intermediário e parar se houver decisão material. Não exigir aprovação a cada tarefa interna.

### B02-A — Economia e loja funcional

Antes de implementar a política definitiva, obter decisão D01–D02 (seção 10). Trabalho independente autorizado pode avançar com fixtures explícitas sem consolidar regras.

- Separar moedas, capacidade máxima, maestria e cristais brutos da run. Reutilizar mecanismo de crédito terminal idempotente, inclusive derrota. Manter limiares 20/50 baseados no total da run; gastar maestria nunca altera horda ou moedas.
- Aplicar tema aprovado à loja principal e navegação Loja/Mastery Tree. A árvore pode ser destino provisório não funcional até B03; sem botão de compra enganoso.
- Novo jogador: 5 moedas, 2 ofertas Common, Rare/Epic bloqueados; remover 3 pacotes gratuitos. Preços Common 3, Rare 5, Epic 7. Capacidade inicial 5 e maestria 0 são defaults de teste a confirmar.
- Compra transacional: verificar slot, desbloqueio, saldo e reserva; debitar e reservar uma vez. Sem saldo negativo, compra duplicada, reserva perdida ao navegar ou renovação indevida. Não entregar herói na compra.
- Abrir pacotes reservados na preparação; impedir spawn inimigo até concluir abertura. Preservar reinício limpo e fim de run. Para testar o fluxo antes do B02-B, usar adaptador/pool de teste claramente identificado, sem transformar sorteio anterior em regra final.
- Preparar interfaces de estado e configuração para capacidade, ofertas e desbloqueios a serem modificados pela árvore, sem implementar a árvore antecipadamente.

**Aceite B02-A:** 5 moedas/duas ofertas Common/sem grátis; compra de um Common deixa 2 moedas, segunda compra bloqueada por saldo; Rare/Epic não compráveis; reserva e abertura únicas; retorno vitória/derrota e reposição conforme regra aprovada (ou fixture indicada). UI da loja ampla, consistente e com recursos separados. Verificar V02-01–04, 07 e 09 no escopo desta entrega. Apresentar demonstração da loja e pendências de pool/raridade. Se a reposição ainda não foi decidida, não marcar aceite de V02-09 definitivo.

### B02-B — Heróis, tiers e pacotes

Antes de estabilizar os atributos e sorteios, obter decisões D03–D04. Não aplicar os HP/ATK da raridade antiga sobre os novos tiers.

| Tier | HP base | ATK base | Classes e bônus de +1 ponto por atributo |
|---|---:|---:|---|
| 1 | 4 | 2 | Knight +HP; Archer +MOVE SPD; Mage +ATK; Assassin +ATK SPD |
| 2 | 7 | 3 | Tank +HP; Barbarian +ATK; Cleric +ATK REACH; Firemage +ATK e +ATK REACH; Bard +ATK REACH |
| 3 | 9 | 4 | Paladin +HP; Lancer +ATK e +MOVE SPD; Druid +HP e +ATK SPD; Necromancer +ATK e +ATK REACH; Alchemist +MOVE SPD |

- Cadastrar 14 definições de classe e associar sprites existentes. Usar Resource/dados existentes quando adequado; não duplicar cenas e scripts por classe sem necessidade.
- Calcular bônus de classe uma única vez: +1 direto em HP/ATK; conversões de velocidade, cadência e alcance configuráveis (hipótese +10% por ponto). Preservar parâmetros existentes de Knight/Mage/Archer onde compatíveis; apresentar perfis básicos melee/ranged e valores das demais classes para aprovação. Ver tabela de valores efetivos no HTML.
- Manter Sprite2D estático, 64×64 como referência, translação, flip_h e último lado em movimento vertical/parado. Ataque sem animação e morte imediata, com invalidação lógica, colisão desativada e recompensa única. Sem habilidades especiais, spritesheets ou efeitos de morte.
- Definir pacotes Common/Rare/Epic com preço, ofertas, unlock, pool elegível, pesos e sprite. Separar pack_type, hero_tier e possível hero_rarity. Um herói por pacote; duplicatas independentes. Validar IDs, preço, pesos, pools e seed. Se necessário, usar apenas fixture de tier do HTML: 85/14/1, 30/60/10, 10/40/50; não aprovar como probabilidade definitiva.
- Integrar sorteio e atributos à preparação e à run real. Remover adaptadores provisórios que não sejam necessários para testes; fixtures de teste não devem vazar para modo normal sem decisão registrada.

**Aceite B02-B:** 14 classes instanciáveis e HP/ATK efetivos corretos; bônus de velocidade/alcance aplicados conforme decisão; pools válidos, seed reproduzível e herói sempre elegível; uma compra gera exatamente uma abertura/unidade; combate e reset preservados. Testar V02-04–06 e V02-11 pertinentes. Avaliar dominância das quatro classes com dois bônus, sem alterá-los unilateralmente.

**Entrega do bloco:** compra → preparação → sorteio → combate → resultado → retorno à loja, com regras novas e 14 classes. Relatar estado de cada decisão de economia e balanceamento antes de recomendar B03.

## 7. B03 — Mastery Tree e progressão permanente

**Objetivo:** transformar cristais em evolução permanente com uma árvore pequena, funcional e expansível. Confirmar D05–D06 antes de consolidar custos, efeitos e save.

### Tarefas agrupadas

- Criar árvore de nós conectados com seis regiões: Loja, Pacotes, Heróis (extensível a uma subárvore por classe), Gameplay, Torre, Geral. Usar ícones gratuitos compatíveis ou quadrados provisórios. Navegação confortável; pan/zoom conforme escopo aprovado, sem árvore gigantesca.
- Modelo orientado a dados: ID, grupo, nome, descrição, custo, requisitos, posição, ícone, efeito, estado adquirido. Estados bloqueado/disponível/selecionado/adquirido e feedback de saldo insuficiente.
- Painel de detalhes, seleção sem gasto, ação explícita de compra. Validar custo, requisitos e saldo novamente ao adquirir. Impedir ciclos, compras duplicadas e efeitos acumulados ao recarregar. Aplicar modificadores com base + melhorias adquiridas.
- Priorizar desbloqueios reais da loja. Usar a tabela de nós do HTML §08 como proposta, não regra definitiva:

| Nó proposto | Custo | Efeito | Requisito |
|---|---:|---|---|
| coins_1 | 5 | +1 capacidade | — |
| coins_2 | 10 | +1 capacidade | coins_1 |
| common_offer | 5 | +1 oferta Common | — |
| rare_unlock | 10 | +1 oferta Rare | common_offer |
| epic_unlock | 20 | +1 oferta Epic | rare_unlock + coins_2 |
| pack_luck | 10 | efeito de probabilidade indefinido; não comprável | common_offer |
| knight_hp | 5 | +1 HP Knight | — |
| drag_speed | 5 | cooldown 5 → 4,5 s | — |
| tower_hp | 5 | +5 HP torre | — |
| mastery_gain | 10 | +10% de recompensa de maestria | — |

- Confirmar reposição de capacidade e ofertas recém-desbloqueadas. Epic precisa de capacidade compatível com custo 7; não disponibilizar compra sem saldo. Aplicar upgrades de combate na próxima run. Não alterar total bruto de cristais/limiares ao aplicar mastery_gain. Definir arredondamento antes de habilitar esse nó.
- Persistência: propor/reutilizar save local versionado; se aprovado, preservar saves v0.1, definir dados persistentes, migração segura, escrita robusta e tratamento de save ausente/inválido. Não destruir saves para testar. Se persistência não for autorizada, progressão de sessão e limitação explícita, a ser aceita pelo usuário antes da conclusão.
- Integrar com loja, economia e atributos existentes, sem reimplementar esses sistemas.

**Checkpoint:** apresentar configuração de nós, dependências, custos, efeitos e política de persistência para decisão antes de consolidar. Trabalho estrutural independente pode avançar dentro da autorização recebida. Após implementação, demonstrar aquisição, desbloqueio Rare/Epic, efeitos em próxima run, retorno à loja e persistência quando aprovada.

**Aceite B03:** árvore utilizável; todas as melhorias acordadas com efeitos reais; nenhuma melhoria indefinida comprável; débito único e dependências válidas; capacidade 5→7 pela cadeia proposta se aprovada; ofertas desbloqueadas corretamente; sem efeitos duplicados ao reabrir/reiniciar/carregar; teste de save/load ou limitação aprovada. Cobrir V02-07–10 e regressões pertinentes de V02-02/03/05/11.

## 8. B04 — Integração, refinamento e conclusão

**Objetivo:** concluir uma build Windows x64 v0.2.0 funcional e com experiência coerente, não expandir escopo.

- Integrar tema aprovado às telas restantes (preparação, arena/HUD, resultados, árvore), revisar foco, mouse, resolução, legibilidade, estados e navegação. Preservar sprites estáticos e gameplay.
- Executar ciclo real de progressão: novo jogador, comprar Common, abrir, jogar, obter maestria, adquirir melhorias, desbloquear ofertas, retornar e repetir. Testar derrota e vitória com seed controlada, progressão de hordas 20/50, chefe único no nível 3 e nenhuma fase 4.
- Avaliar primeira run com um único herói, duração, dificuldade, tempo até desbloqueios, frequência de pacotes, variedade de classes, dano, sobrevivência, agência e desempenho. Propor ajustes com dados; aplicar somente ajustes autorizados.
- Executar regressão completa V02-01–12, adaptando os testes anteriores P01/P02/P10 às regras novas e preservando os demais cenários aplicáveis. Não enfraquecer asserts para ocultar falhas.
- Corrigir bugs bloqueantes dentro do escopo. Separar problemas críticos, ajustes de balanceamento e polimento futuro.
- Exportar Windows x64 release 0.2.0 com pipeline do Studio, destino novo e smoke test. Exemplo histórico a conferir: `python -B tools/build.py ../projects/ashen-souls --version 0.2.0 --mode release --zip --smoke`. Usar caminhos/executáveis reais do ambiente. Preservar EXE/PCK/DLLs juntos e manter builds fora do Git.
- Apresentar build, resultados de testes, limitações, riscos restantes, decisões e checklist final. Aguardar aceite explícito do usuário. Não publicar release/commit/push sem autorização.

**Aceite B04:** V02-01–12 verificados com evidência; vitória/derrota controladas, loop repetível, progressão funcional, sem regressões críticas e build Windows executável. Qualquer exceção (por exemplo, save de sessão em vez de persistência) precisa de aceite explícito e registro; arte provisória permitida. Não declarar concluído apenas por compilar.

## 9. Matriz de validação e definição de pronto

A especificação HTML contém os critérios completos; esta matriz vincula-os às entregas. A validação final é de responsabilidade do B04, mesmo quando um teste já passou em bloco anterior.

| Critério | Cobertura principal | Verificação resumida |
|---|---|---|
| V02-01 | B01/B02/B04 | UI ampla, consistente, responsiva, cursor, estados e foco |
| V02-02 | B02/B03 | 5 moedas, duas ofertas Common, preços, bloqueios e sem grátis |
| V02-03 | B02/B03 | compra/reserva única, saldo e navegação sem renovação indevida |
| V02-04 | B02 | abrir uma vez, preparação sem inimigos, iniciar e retornar |
| V02-05 | B02/B03 | 14 classes, atributos/bônus, translação/flip, ataque/morte |
| V02-06 | B02/B03 | pools/pesos/seed válidos, tier/raridade separados |
| V02-07 | B02/B03 | recompensa de maestria única, saldo separado da run/moedas |
| V02-08 | B03 | requisitos, custos, aquisição e efeitos reais |
| V02-09 | B02/B03 | reposição aprovada, sem deadlock econômico |
| V02-10 | B03 | persistência segura se aprovada; exceção documentada e aceita |
| V02-11 | B02/B03/B04 | regressão combate, drag 5 s base, 20/50, boss único, reset |
| V02-12 | B04 | vitória/derrota, playtest e build Windows |

Usar validação existente do jogo/Studio; preservar `GODOT_SMOKE_OK` sob `--studio-validate` após inicialização real. Verificar se `tools/validate.py` e seus argumentos continuam compatíveis; não executar teste de movimento antigo como se representasse gameplay atual. Headless não substitui teste visual, mouse físico, escala ou desempenho. Quando o Codex não conseguir verificar uma ação manual, fornecer passos curtos ao usuário e marcar como pendente. Registrar comando, resultado, seed e evidência relevante.

**Definição de conclusão v0.2:** todos os blocos aceitos pelo usuário; critérios aplicáveis aprovados com evidência; decisões críticas resolvidas ou exceções explicitamente aceitas; sem bugs bloqueantes; documentação local atualizada e build disponível. Não exigir arte definitiva, animações, níveis 4–10, habilidades especiais ou integração Steam.

## 10. Registro de decisões pendentes

Não perguntar tudo no kickoff. Apresentar decisões agrupadas quando a entrega correspondente for autorizada; verificar antes se o usuário já respondeu. Registrar valor aprovado, data, origem e efeito em DECISIONS.md.

| ID | Momento | Decisão | Proposta / referência |
|---|---|---|---|
| D00 | B01 | Identidade visual, escala | Duas alternativas; escolher direção; mudança de viewport somente com análise |
| D01 | B02-A | Capacidade inicial, maestria inicial, reposição/renovação, capacidade recém-ampliada | 5 capacidade/0 maestria; reabastecer e renovar após run, não ao navegar |
| D02 | B02-A | Política de oferta/reserva e início da run | uma compra por slot; exigir pacote adquirido; preservar reserva durante navegação |
| D03 | B02-B | Relação tier/raridade, pools, probabilidades | tabela de fixture do HTML apenas para testes; esclarecer “Tier 3 — Rare” |
| D04 | B02-B | Conversões e perfis básicos das 11 classes novas | +10% por ponto; definir velocidades/cadência/alcance/ataque |
| D05 | B03 | Nós, custos, requisitos, efeitos, arredondamento de maestria e novos slots | tabela provisória do HTML; pack_luck bloqueado enquanto indefinido |
| D06 | B03 | Persistência e compatibilidade | save local versionado com migração segura; alternativa de sessão requer aceite |
| D07 | B04 | Balanceamento final | ajustar a partir de playtests, incluindo início com só um Common |

Se a decisão já tiver sido tomada localmente, confirmar evidência em documentação e não reabrir sem motivo. Hipótese não aprovada não é um bloqueio universal: executar trabalho independente já autorizado e registrar a limitação.

## 11. Documentação local e continuidade

- Ler AGENTS.md e README.md do jogo, docs/GAME_DESIGN.md, TASKS.md, DECISIONS.md e CONTEXT.md quando existentes; usar .studio-path e as skills pertinentes. Não recriar documentação redundante.
- Registrar referência exata a este plano e ao HTML v0.2. Manter `docs/TASKS.md` (ou equivalente existente) como fonte de status **local e vivo**, com IDs B01–B04, tarefas internas, checkpoints, critérios e evidências. Estados: pendente, autorizado, em andamento, bloqueado, em revisão, aceito. “Implementado” não é “aceito”.
- Usar `docs/DECISIONS.md` para decisões aprovadas e hipóteses explicitamente identificadas; `docs/CONTEXT.md` para estado, arquitetura atual, última entrega, pendências, próximos passos; inventário de terceiros para licenças. Preservar histórico v0.1.
- Este plano remoto define execução, não é um quadro de status atualizado automaticamente. Não editar/publicar documentação remota ou código sem autorização. Se houver divergência relevante, registrar e solicitar ajuste.
- Antes de nova sessão: ler resumo/decisões/tarefas e inspecionar Git; não repetir trabalho concluído. Não recomeçar B01 por padrão se já houver evidência de avanço. Verificar escopo autorizado no turno.

### Relatório obrigatório ao fim de cada entrega ou bloqueio

```text
ASHEN SOULS v0.2 — RELATÓRIO DE ENTREGA
Entrega autorizada: [ID e limite]
Estado: [implementado / em revisão / bloqueado / aceito pelo usuário]
Entregue: [mudanças, arquivos principais e comportamento verificável]
Como testar: [passos no Godot / build / cena]
Validação: [comandos, resultados, seeds, testes não realizados]
Decisões: [confirmadas, provisórias, solicitações ao usuário]
Assets: [novos, licenças, faltantes/placeholder quando relevante]
Riscos ou bloqueios: [impacto e alternativa]
Progresso:
  B01 — [estado e trabalho restante]
  B02 — [estado B02-A/B02-B e trabalho restante]
  B03 — [estado e trabalho restante]
  B04 — [estado e trabalho restante]
Próximas entregas disponíveis: [IDs, objetivo, dependências, aceite]
Recomendação: [próxima entrega concreta e motivo]
Aguardando minha autorização para: [ação exata a ser escolhida]
```

Ser objetivo; não duplicar todo o plano a cada relatório. Sempre listar as etapas pendentes, inclusive as bloqueadas, e indicar o que pode ser feito na sequência. **Parar ao entregar o relatório.**

## 12. Primeira sessão — prompt de início

Enviar no workspace Ashen Souls (não Ambiente). Modelo sugerido: GPT-6.2 Sol / Medium, se disponível; não alterar configuração global para isso.

> Vamos iniciar oficialmente o protótipo 0.2 do Ashen Souls.
>
> Leia integralmente o plano operacional:
> https://codex-game-studio.vercel.app/ashen-souls/development-plan-v0.2.md
>
> Leia a especificação funcional:
> https://codex-game-studio.vercel.app/ashen-souls/prototype-v0.2.html
>
> Use como fallback os arquivos correspondentes em https://github.com/patrck-dev/codex-game-studio/tree/main/ashen-souls. O Master GDD representa a visão final, não amplia o escopo.
>
> Leia AGENTS.md e a documentação local pertinente. Inspecione o estado real do jogo, Git, configurações, assets e testes; preserve o que funciona e mudanças locais. Atualize o controle de progresso conforme o plano.
>
> Autorizo exclusivamente o início do B01 — Identidade visual e assets, tarefas B01-A a B01-D, até apresentar duas alternativas visuais em uma cena isolada. Os sprites dos 14 heróis já estão no projeto: inventarie e preserve. Está autorizado a baixar, extrair, validar, adaptar tecnicamente e usar assets gratuitos com licença comercial compatível, incluindo UI, cursor, pacotes, moeda e ícones de melhorias. Registre licenças; use placeholders quando necessário.
>
> Trabalhe com autonomia técnica dentro da entrega autorizada, sem pedir aprovação para cada tarefa pequena. Informe o andamento em pontos relevantes. Não altere gameplay, não aplique o tema às telas reais antes da aprovação, não consolide hipóteses, não inicie B02 ou outros blocos por conta própria. Não gaste créditos, instale ferramentas, faça commits ou push sem autorização.
>
> Ao terminar, apresente as alternativas, como testá-las, alterações, testes, decisões, bloqueios, estado de todos os blocos, tarefas pendentes e a próxima entrega recomendada. Aguarde minha escolha e autorização explícita para continuar. Comunique-se em português brasileiro.

---

**Fora do escopo:** novos sistemas de infraestrutura, habilidades especiais, animações de personagens, efeitos de morte, arte final obrigatória, hordas 4–10, economia comercial, Steam e demais funcionalidades do Master GDD não incluídas na v0.2.

# Ashen Souls — Expansão: combate por cartas e exploração do mundo

**Data:** 18/12/2026 · **Estado:** concepção aprovada como direção de design; implementação futura. Este documento não comprova alterações no runtime nem autoriza migrações.

## 1. Visão e objetivos
Ashen Souls permanece um jogo single-player de defesa da torre central, com heróis autônomos, reposicionamento tático, estética dark medieval fantasy e progressão roguelike. A expansão acrescenta combate por cartas em tempo real e um mapa não linear de fases. A intenção é aumentar decisões significativas e consequências: escolha, timing, posicionamento, custo de oportunidade e sinergia, sem exigir microgerenciamento constante.

## 2. Energia durante a partida
- Inimigos eliminados geram pequenas quantidades de progresso na Energy Bar.
- Cada preenchimento completo gera um Energy Point. A barra volta a acumular progresso para o próximo ponto.
- Pontos disponíveis são consumidos ao jogar cartas; a capacidade máxima limita o armazenamento.
- Capacidade inicial prevista: 2 ou 3 pontos (valor ainda não definido). Capacidade máxima e saldo inicial são atributos distintos.
- A Mastery Tree permitirá progressão permanente da capacidade de energia. Geração, energia inicial e eficiência são possibilidades ainda não aprovadas; geração e eficiência podem ser matematicamente redundantes.
- A relação com a Soul Bar atual, excedentes ao atingir o limite, valores de geração e saldo inicial permanecem em aberto.

## 3. Aquisição e utilização de cartas
A seleção roguelike existente (três opções) passa a adicionar a carta escolhida à mão, em vez de executar imediatamente seu efeito. A mão fica na parte inferior da HUD, acessível durante o combate. Cada carta exige uma quantidade de energia.
Fluxo: selecionar carta → arrastar para a arena → escolher posição/alvo quando aplicável → soltar → validar → consumir energia → executar efeito → remover carta da mão.
A validação antes do consumo, retorno sem custo em caso de cancelamento e remoção após uso são recomendações de interação a confirmar; reciclagem e descarte ainda não definidos.
As cartas atuais deverão ser avaliadas para adaptação, incluindo dano, suporte, invocação/recrutamento de heróis, contratos e melhorias. A invocação de heróis por carta não implica liberar invocações de unidades auxiliares para outras classes além do Necromancer.
Feedback recomendado: custo visível, estado indisponível por falta de energia, hover para leitura, prévia de área/alvo ou herói, indicação de alvo inválido e animação de consumo. HUD compacta, sem ocultar a arena.
Exemplos de decisão: guardar chuva de flechas até uma grande horda se concentrar; curar aliados quando feridos; reservar energia para uma ameaça iminente; reforçar uma região vulnerável. Usar cartas imediatamente não deve ser sempre ótimo. Consequências devem emergir do combate, não de punições artificiais.

## 4. Coleções por classe
Cada classe terá aproximadamente cinco cartas próprias no escopo inicial. Archer, Warrior, Barbarian, Assassin, Necromancer, Paladin, Cleric, Alchemist e demais classes seguem a mesma referência; não é uma lista exaustiva do elenco.
Card Class identifica a classe temática; Card Type identifica o comportamento. Tipos preliminares: Active (efeito direto), Support (cura, proteção ou buff), Summoning (recrutamento/invocação autorizada). Outros tipos poderão acomodar efeitos legados.
Exemplos exploratórios, não especificações finais:

| Classe | Identidade sugerida |
|---|---|
| Archer | Projéteis, precisão, ataques à distância; chuva de flechas e suporte ao ataque à distância |
| Warrior | Defesa e combate corpo a corpo |
| Barbarian | Força bruta e dano em área |
| Assassin | Velocidade e dano concentrado |
| Necromancer | Necromancia e invocações autorizadas |
| Paladin | Proteção e combate sagrado |
| Cleric | Cura e fortalecimento |
| Alchemist | Compostos e explosões |

Exemplos de Archer a avaliar: Arrow Rain, Piercing Shot, Rapid Fire, Eagle Eye, Deadly Precision, Reincarnate Archer. A lista é um brainstorm de seis candidatos, não uma definição das cinco cartas finais. Custos, efeitos, duração e alvos serão especificados posteriormente.
Class Deck designa provisoriamente o conjunto de cartas de uma classe, não uma confirmação de construção de decks antes da partida.

## 5. World Map
O jogo passa a oferecer uma rede de fases interconectadas, inspirada visualmente na constelação de nós de Path of Exile. Cada nó convencional representa uma fase; conexões representam caminhos de acesso. Não é uma árvore de atributos.
- Stage Node: fase convencional, pequeno círculo.
- Boss Node: desafio de chefe, com destaque visual.
- Event Node: eventos especiais, ainda em avaliação.
O jogador começa em um ponto inicial e pode escolher qualquer fase acessível conectada às fases concluídas. Recomenda-se manter ramificações anteriores acessíveis. Não há sequência linear obrigatória.
Regiões e caminhos temáticos permitem controlar a introdução de classes e cartas. Para desbloquear Necromancer, por exemplo, o jogador percorre fases até o desafio/região correspondente, obtendo acesso ao herói e seus packs. Nomes, topologia e requisitos exatos não definidos.
Estados visuais recomendados: Locked, Available, Completed, Selected. Exibir recompensas relevantes no mapa e detalhes da fase ao selecionar: dificuldade, restrições, objetivos, recompensas e estado.

## 6. Fases configuráveis
Reutilizar uma estrutura comum de defesa de torre com variações orientadas a dados: dificuldade, composição e frequência de hordas, duração, arena, chefes, classes permitidas, cartas permitidas, condições energéticas, objetivos e recompensas. Estes são parâmetros candidatos, não exigências para toda fase.
Exemplos: fase limitada a Warrior e Archer; desafio de Necromancer e Alchemist; fase de desbloqueio de classe. A disponibilidade de classes em desafios anteriores ao desbloqueio permanente precisa ser definida.
Nós de chefe devem oferecer desafios destacados; eventos especiais e suas regras ainda não definidos.

## 7. Recompensas e Card Packs
Fases podem conceder materiais, packs de classe e desbloqueios de heróis. Materiais e usos fora da partida serão definidos futuramente. Algumas fases exibem explicitamente seus packs, permitindo que o jogador escolha rotas para buscar, por exemplo, Archer Card Packs.
Cada pack pertence a uma classe e concede uma ou mais cartas dessa coleção; quantidade e distribuição ainda indefinidas. A abertura deve promover descoberta, surpresa e colecionismo. A coleção cresce permanentemente, ampliando as possibilidades para desafios futuros.
Separar Card Collection (cartas desbloqueadas fora da partida) de Card Hand (cartas temporárias adquiridas na partida). A regra que transforma a coleção em ofertas roguelike ainda precisa ser definida. Duplicatas, raridade, recompensas de repetição e eventual montagem de decks permanecem em aberto.

## 8. Ciclos e progressão
**Combate:** eliminar inimigos → gerar energia → adquirir cartas por seleção roguelike → armazenar → escolher momento/alvo → gastar energia → aplicar efeito → defender a torre.
**Mundo:** escolher fase acessível → enfrentar desafio → concluir → receber recompensas → ampliar coleção/desbloquear heróis → escolher novos caminhos.
A exploração controla acesso a conteúdo; a Mastery Tree aprimora capacidades; a coleção amplia repertório; a Run Progression evolui temporariamente a partida. Recomenda-se distinguir progressão horizontal (opções) e vertical (poder), sem pressupor que toda carta nova seja mais forte.

## 9. Recomendações técnicas (não autorizam implementação)
- Modelos orientados a dados: CardDefinition (id, classe, tipo, custo, regra de alvo, efeito, localização); StageDefinition (id, vizinhos, tipo, restrições, configuração de combate, recompensas); PackDefinition (classe, pool, quantidade); estado de run (energia, progresso, mão); estado persistente (fases concluídas, classes e cartas desbloqueadas).
- Separar validação de uso, execução de efeitos e apresentação. Evitar cobrança dupla e efeitos em drops inválidos.
- Reutilizar lógica de combate, manter parâmetros configuráveis e preservar sistemas aprovados, desempenho e saves até migração explicitamente autorizada.
- Riscos: snowball por geração de energia baseada em kills; excesso de microgerenciamento; bloqueios de progressão por recompensas aleatórias; produção excessiva de fases únicas; conflitos entre energia e Soul Bar e entre coleção e contratos atuais.
- Validação futura: geração e limite de energia; seleção sem efeito imediato; uso válido/inválido; restrições de fase; acesso por conexões; persistência de desbloqueios e recompensas; testes de combate e desempenho direcionados. Usar saves isolados.

## 10. Decisões em aberto
Energia: capacidade inicial exata, saldo inicial, ganho por inimigo, excedente, relação com Soul Bar, melhorias específicas.
Cartas: limite da mão, frequência de ofertas, mão cheia, descarte, reciclagem, pausa/desaceleração durante drag, regras espaciais, custos, efeitos, duração, raridade, cartas neutras, dependência da presença de herói, upgrades e decks personalizados.
Mundo: quantidade de fases, classes iniciais, topologia, requisitos regionais, repetição, primeira conclusão versus recorrência, eventos, recompensas de chefes, visibilidade e caminhos secretos.
Economia: materiais e usos, quantidade/probabilidade dos packs, duplicatas, relação com Soul Contracts, Ashes, Hero Souls e demais recursos legados.
Nenhuma dessas decisões deve ser antecipada como implementação aprovada.

## 11. Próximo gate
Validar este documento conceitual antes de atualizar o Master GDD, definir especificações detalhadas ou elaborar etapas de implementação. Preservar o jogo atual até autorização explícita.

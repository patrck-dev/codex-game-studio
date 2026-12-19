# Ashen Souls — Expansão: combate por cartas e exploração do mundo

**Data:** 18/12/2026 · **Estado:** concepção aprovada como direção de design; implementação futura. Este documento não comprova alterações no runtime nem autoriza migrações.

## 1. Visão e objetivos
Ashen Souls permanece um jogo single-player de defesa da torre central, com heróis autônomos, reposicionamento tático, estética dark medieval fantasy e progressão roguelike. A expansão acrescenta combate por cartas em tempo real e um mapa não linear de fases. O objetivo principal da campanha é derrotar todos os chefes do World Map. A intenção é aumentar decisões significativas e consequências: escolha, timing, posicionamento, custo de oportunidade e sinergia, sem exigir microgerenciamento constante.

## 2. Energia durante a partida
- Inimigos eliminados geram Essence (Essência), recurso de combate que preenche a Energy Bar e é distinto dos Energy Points consumidos pelas cartas.
- Cada preenchimento completo gera um Energy Point. A barra volta a acumular progresso para o próximo ponto.
- Pontos disponíveis são consumidos ao jogar cartas; a capacidade máxima limita o armazenamento.
- Capacidade máxima inicial aprovada: 3 pontos. Capacidade máxima e saldo inicial são atributos distintos.
- A Mastery Tree permitirá progressão permanente da capacidade máxima de energia e redução da quantidade de recurso necessária para gerar um ponto. Nome aprovado: Essence (não Soul Essence). Quantidade base e saldo inicial permanecem pendentes.
- A relação com a Soul Bar atual, excedentes ao atingir o limite, valores de geração e saldo inicial permanecem em aberto.

## 3. Aquisição e utilização de cartas
A seleção roguelike existente (três opções) passa a adicionar a carta escolhida à mão, em vez de executar imediatamente seu efeito. A aquisição passa a ocorrer por tempo de combate ativo (Card Draft), não por mortes, Ashes ou preenchimento da Soul Bar. O temporizador só avança enquanto houver espaço na mão; com a mão cheia fica suspenso. Capacidade inicial máxima: 3 cartas, ampliável pela Mastery Tree. Intervalo exato, primeiro Draft e recompensas extraordinárias ainda a definir; 30 segundos é referência proposta. A mão fica na parte inferior da HUD, acessível durante o combate. Cada carta exige uma quantidade de energia.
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
Estados visuais: Hidden, Discovered/Locked, Available, Completed; Selected como estado de interface. Revelação progressiva conforme seção 11.16. Exibir recompensas relevantes no mapa e detalhes da fase ao selecionar: dificuldade, restrições, objetivos, recompensas e estado.

## 6. Fases configuráveis
Reutilizar uma estrutura comum de defesa de torre com variações orientadas a dados: dificuldade, composição e frequência de hordas, duração, arena, chefes, classes permitidas, cartas permitidas, condições energéticas, objetivos e recompensas. Estes são parâmetros candidatos, não exigências para toda fase.
Exemplos: fase limitada a Warrior e Archer; desafio de Necromancer e Alchemist; fase de desbloqueio de classe. A disponibilidade de classes em desafios anteriores ao desbloqueio permanente precisa ser definida.
Nós de chefe devem oferecer desafios destacados; eventos especiais e suas regras ainda não definidos.

## 7. Recompensas e Card Packs
Fases podem conceder materiais, packs de classe e desbloqueios de heróis. Souls específicas de classe são recurso de aprimoramento individual obtido exclusivamente por participação em vitórias (seção 11.17); outros materiais e usos permanecem indefinidos. Algumas fases exibem explicitamente seus packs, permitindo que o jogador escolha rotas para buscar, por exemplo, Archer Card Packs.
Cada pack pertence a uma classe e concede uma ou mais cartas dessa coleção; quantidade e distribuição ainda indefinidas. A abertura deve promover descoberta, surpresa e colecionismo. A coleção cresce permanentemente, ampliando as possibilidades para desafios futuros.
Separar Card Collection (cartas desbloqueadas fora da partida) de Card Hand (cartas temporárias adquiridas na partida). A regra que transforma a coleção em ofertas roguelike ainda precisa ser definida. Duplicatas, raridade, recompensas de repetição e eventual montagem de decks permanecem em aberto.

## 8. Ciclos e progressão
**Combate:** eliminar inimigos → gerar energia; sobreviver durante tempo ativo com espaço na mão → Card Draft → armazenar carta; escolher momento/alvo → gastar energia → aplicar efeito → defender a torre. Aquisição e utilização são mecanismos independentes.
**Mundo:** escolher fase acessível → enfrentar desafio → concluir → receber recompensas → ampliar coleção/desbloquear heróis → escolher novos caminhos.
A exploração controla acesso a conteúdo; a Mastery Tree aprimora exclusivamente capacidades globais e a torre; Hero Mastery aprimora individualmente os heróis; a coleção amplia repertório; a Run Progression evolui temporariamente a partida. Recomenda-se distinguir progressão horizontal (opções) e vertical (poder), sem pressupor que toda carta nova seja mais forte.

## 9. Recomendações técnicas (não autorizam implementação)
- Modelos orientados a dados: CardDefinition (id, classe, tipo, custo, regra de alvo, efeito, localização); StageDefinition (id, vizinhos, tipo, restrições, configuração de combate, recompensas); PackDefinition (classe, pool, quantidade); estado de run (energia, progresso, mão); estado persistente (fases concluídas, classes e cartas desbloqueadas).
- Separar validação de uso, execução de efeitos e apresentação. Evitar cobrança dupla e efeitos em drops inválidos.
- Reutilizar lógica de combate, manter parâmetros configuráveis e preservar sistemas aprovados, desempenho e saves até migração explicitamente autorizada.
- Riscos: snowball por geração de energia baseada em kills; excesso de microgerenciamento; bloqueios de progressão por recompensas aleatórias; produção excessiva de fases únicas; conflitos entre energia e Soul Bar e entre coleção e contratos atuais.
- Validação futura: geração e limite de energia; seleção sem efeito imediato; uso válido/inválido; restrições de fase; acesso por conexões; persistência de desbloqueios e recompensas; testes de combate e desempenho direcionados. Usar saves isolados.

## 10. Decisões em aberto
Energia: saldo inicial, quantidade de Essence por inimigo, limiar por ponto, excedente, destino da Soul Bar e Ashes, níveis e custos das melhorias.
Cartas: teto final da mão, intervalo exato e primeiro Draft, descarte, reciclagem, pausa/desaceleração durante drag, regras espaciais, custos, efeitos, duração, raridade, cartas neutras, dependência da presença de herói, upgrades e decks personalizados.
Mundo: quantidade de fases, classes iniciais, topologia, requisitos regionais, repetição, primeira conclusão versus recorrência, eventos, recompensas de chefes, regras de caminhos secretos; revelação progressiva definida na seção 11.16.
Economia: materiais e usos, quantidade/probabilidade dos packs, duplicatas, relação com Soul Contracts, Ashes, Hero Souls e demais recursos legados.
Nenhuma dessas decisões deve ser antecipada como implementação aprovada.

## 11. Interfaces e progressão individual — decisões aprovadas em 18/12/2026

### 11.1 World Map e HUD conceituais
O protótipo HTML demonstra uma constelação orgânica, não linear, com 14 territórios identificados por sprites de classe, limites discretos, conexões internas e entre regiões, múltiplas rotas iniciais, nós comuns cinza, chefes vermelhos com caveira e nós surpresa azuis com interrogação. Navegação por arraste e zoom pela roda, inicial de 160% centralizado no ponto de partida; visão geral retorna a 100%. As quantidades de nós e a topologia são demonstrativas. A HUD de combate apresenta torre central, heróis e inimigos, mão inferior central parcialmente sobreposta à borda e energia no canto inferior esquerdo; custo indicado em círculo azul sem texto redundante.

### 11.2 Collection
Nome aprovado: Collection (Coleção). Catálogo permanente, separado de eventual Deck Builder. Elenco oficial: Alchemist, Archer, Assassin, Barbarian, Bard, Cleric, Druid, Fire Mage, Guardian, Knight, Lancer, Mage, Necromancer, Paladin. Knight substitui a referência preliminar a Warrior neste documento. Aproximadamente cinco cartas por classe, cerca de 70 no escopo inicial, sem obrigatoriedade de quantidade idêntica no catálogo final. Menu lateral com sprites, nomes e progresso por classe; galeria com artes e molduras PNG oficiais; cabeçalho com progresso total. Filtros por classe, descoberta, custo energético e tipo (Offensive, Support, Recruitment; taxonomia final a validar). Cartas descobertas exibem arte, nome, custo e categoria; desconhecidas ocultam nome, arte e efeito, exibindo interrogação; novas recebem indicador NEW. Inspeção ampliada das descobertas com efeito e origem quando definidos. O protótipo simula 29 descobertas e 41 desconhecidas; associações, custos e efeitos não constituem catálogo aprovado.

### 11.3 Heroes e economia regional
Tela Heroes com lista lateral ampliada das 14 classes, sprites coloridos para desbloqueados e silhuetas escuras para bloqueados. Selecionar bloqueado indica território de desbloqueio e impede compras. Centro: sprite ampliado, atributos, rank, progresso e saldo de Souls da classe. Direita: painel compacto de melhorias e arsenal (Basic Attack, Primary Skill, Ultimate Skill). Recursos individuais obtidos pela participação efetiva em fases concluídas com vitória, independentemente do território (Knight Souls, Archer Souls etc.), conforme seção 11.17, destinados exclusivamente à classe correspondente; não exibir 14 saldos na HUD global. Recompensas por nó e repetição ainda indefinidas. A adaptação de Hero Souls legadas exige planejamento e autorização de migração.

### 11.4 Aprimoramentos permanentes
Seis categorias independentes, cinco níveis sequenciais I–V por categoria, total de 30 compras. Cada compra consome Souls da classe e concede exatamente 1 Mastery Point (MP) acumulado, não consumível. Rank derivado da soma dos níveis comprados, sem custo adicional. Valores iniciais aprovados como referência de design, sujeitos a balanceamento:

| Categoria | Por nível | Máximo | Disponibilidade |
|---|---:|---:|---|
| Attack | +2% | +10% | Rank I |
| Vitality | +4% | +20% | Rank I |
| Attack Speed | +2% | +10% | Rank I |
| Skill Recovery | −2% cooldown | −10% | Rank II |
| Attack Range | +1% | +5% | Rank I |
| Skill Power | +3% | +15% | Rank II |

Custos por nível I–V: 10, 20, 35, 55, 80 Souls. Total 200 por categoria, 1.200 por classe. Aplicação matemática definitiva e interação com cartas e relíquias a validar. A Mastery Tree global não concede aprimoramentos de atributos ou habilidades dos heróis. Skill Power deve ter efeito verificável e adequado à classe; não pressupor amplificação de todos os efeitos. Skill Recovery afeta exclusivamente a Primary Skill nesta proposta. ATK SPD afeta exclusivamente ataque básico.

| Rank | Título | MP acumulados | Marco |
|---|---|---:|---|
| I | Awakened | 0 | Herói e ataque básico |
| II | Adept | 3 | Primary Skill; libera Skill Recovery e Skill Power |
| III | Veteran | 8 | Marco intermediário |
| IV | Elite | 15 | Ultimate Skill |
| V | Ascended | 30 | Desenvolvimento completo |

Rank IV permite aproveitar a Ultimate durante a metade restante da progressão. Rank V não exige pagamento adicional. A interface mostra bônus atual/próximo, custo, níveis adquiridos, MP e marcos; feedback de evolução e revelação de habilidades previsto. Bloquear compras sem saldo, fora da sequência, acima do máximo ou antes do rank exigido. Mastery Rank é permanente e distinto do Hero Level 1–5 durante a partida.

### 11.5 Arsenal e Ultimate Skills
Basic Attack autônomo desde Rank I; Primary Skill atual desbloqueada no Rank II; Ultimate Skill exclusiva desbloqueada no Rank IV. Três cadências independentes; Ultimate automática com cooldown próprio mais longo é a direção proposta, evitando microgerenciamento concorrente com cartas. Preservar recovery de movimento e restrição de invocações auxiliares ao Necromancer. A alteração da disponibilidade da Primary Skill é mudança futura de design, não comportamento atual do runtime.

| Classe | Ultimate conceitual |
|---|---|
| Alchemist | Grand Transmutation |
| Archer | Endless Volley |
| Assassin | Death’s Embrace |
| Barbarian | Cataclysm |
| Bard | Anthem of Legends |
| Cleric | Divine Intervention |
| Druid | Nature’s Wrath |
| Fire Mage | Apocalypse |
| Guardian | Unbreakable Bastion |
| Knight | Blade Storm |
| Lancer | Piercing Tempest |
| Mage | Arcane Singularity |
| Necromancer | Army of the Damned |
| Paladin | Heaven’s Judgment |

Nomes, efeitos, ícones, condições de ativação e cooldowns definitivos pendentes. Ataques básicos e habilidades primárias devem partir das respectivas documentações oficiais; números e rótulos do HTML são ilustrativos.

### 11.6 Arquitetura e validação futura
Persistir por classe desbloqueio, saldo e seis níveis de melhoria; derivar MP, rank e acesso às skills, evitando estados redundantes inconsistentes. Compras atômicas com validação de saldo, rank e sequência. Resolver central de atributos, dados configuráveis e localização EN/PT-BR. Testar limites 0/3/8/15/30 MP, custos, isolamento de Souls por classe, bloqueios, persistência e cadências independentes. Hero Lab e arena compartilham lógica. Usar perfis isolados. O HTML é protótipo interativo sem persistência de produção; não autoriza mudanças na Godot, no Master GDD ou nos saves.

### 11.7 Arena, HUD e distribuição das hordas — decisão aprovada

A mão de cartas ocupa a região inferior central da tela. Reposicionar a torre ligeiramente para baixo em relação ao enquadramento atual, mantendo-a como referência central da área de combate e preservando espaço útil para as cartas.

**Distribuição de spawn:** priorizar bordas laterais esquerda/direita e superior. Permitir entradas pelas diagonais inferiores esquerda/direita, desde que fora da área ocupada pela mão e demais elementos da HUD. Proibir spawn de hordas pela borda inferior central, diretamente atrás ou abaixo da mão de cartas. A restrição é de origem das hordas, não de movimentação dos inimigos já presentes na arena.

**Requisitos técnicos:** configurar setores de spawn e zona inferior de exclusão em função do enquadramento efetivo da arena e da área reservada à HUD, considerando resolução, proporção de tela e escala de interface. Evitar coordenadas fixas dependentes de uma única resolução. O deslocamento exato da torre, dimensões da exclusão e pesos de distribuição entre setores serão definidos na implementação e no balanceamento. Preservar o Lightweight Enemy System e evitar custo adicional por inimigo; preferir validar os pontos de geração no nível do spawner. Reutilizar a configuração nas fases, permitindo variações de composição e cadência sem violar a exclusão inferior central.

**Critérios de aceite futuros:** verificar resoluções menores e proporções suportadas; torre e mão legíveis sem sobreposição indevida; nenhum spawn de horda na região inferior central; entradas laterais, superiores e diagonais inferiores válidas; manutenção do fluxo de combate e desempenho. Não alterar o runtime nesta etapa.

### 11.8 Combate de alta densidade e orquestração de hordas — decisão aprovada

A expansão deve transformar o ritmo de combate: substituir a predominância de entradas pequenas por grupos numerosos e coordenados, alternando entradas individuais e duplas, com grupos de heróis enfrentando grupos de inimigos. A referência de sensação é a satisfação de eliminar grandes hordas em Vampire Survivors, preservando a identidade de Ashen Souls: defesa da torre, heróis autônomos, reposicionamento e intervenção por cartas.

**Escala de combate:** aumentar substancialmente a quantidade simultânea de inimigos e o fluxo de entrada na arena, acompanhados por aumento substancial da capacidade ofensiva, efetividade e resistência dos heróis. Heróis devem conseguir eliminar vários inimigos em intervalos curtos, inclusive simultaneamente quando seu ataque ou habilidade comportar múltiplos alvos, e suportar confrontos intensos. Não transformar todos os ataques em AoE indiscriminadamente: preservar identidades de classe e distinguir dano concentrado, dano em área, proteção e suporte. Ajustar dano, vida, frequência, alcance, quantidade de alvos e composição de hordas conjuntamente; não compensar a densidade apenas inflando HP inimigo. Valores finais dependem de testes.

**Orquestração:** tratar a invasão como uma composição de entradas espaçadas por alguns segundos, alternando grupos individuais e entradas duplas sincronizadas. Exemplos: um grupo pela direita, outro pela esquerda após um intervalo, dois grupos pelo topo, um pela diagonal inferior, ou uma dupla pelas laterais opostas. Não gerar continuamente muitos grupos novos simultaneamente. Inimigos remanescentes podem coexistir com entradas posteriores; a quantidade de grupos ativos depende da eliminação e do balanceamento. A sequência é configuração interna da fase, não informação exibida ao jogador. As setas e setores do HTML são exclusivamente explicativos. Toda a borda superior, incluindo diagonais superiores, e ambas as laterais são prioritárias; diagonais inferiores continuam permitidas fora da exclusão central. Alternar pressão, concentração e breves respiros sem retornar ao padrão dominante de inimigos isolados. Respeitar os setores e a exclusão inferior central da seção 11.7.

**Identidade das fases:** cada fase deve possuir composição de hordas configurável e temática, incluindo concentrações de magos, demônios, esqueletos, orcs, goblins ou combinações coerentes com seu desafio. Os exemplos não autorizam novas espécies ou mecânicas fora do bestiário aprovado. Variar tamanho dos grupos, arquétipos, setores, intervalos, sincronização, sobreposição e intensidade ao longo da fase. Evitar que todas as fases sejam apenas a mesma sequência com números maiores.

**Direção técnica:** recomendar uma camada de configuração de encontros por fase sobre o spawner existente, com grupos e janelas de entrada orientados a dados; evitar lógica individual adicional para coordenar hordas. Preservar E11/E08.1 e o Lightweight Enemy System, cadências independentes e recovery de movimento. Usar efeitos de impacto e eliminação legíveis e eficientes sob alta densidade, evitando excesso de partículas, ruído visual e alocações por morte. A meta vigente de 500 inimigos comuns simultâneos a 60 FPS em combate completo permanece referência sujeita a validação quantitativa, não um limite novo aprovado nem garantia de desempenho. Aumentos além da capacidade validada exigem avaliação técnica.

**Balanceamento e aceite futuro:** testar cenários com poucos heróis (inclusive dois próximos da torre), grupos simultâneos de diferentes setores, fases temáticas e combate completo com cartas. Medir inimigos simultâneos, taxa de entrada e eliminação, sobrevivência dos heróis, pressão sobre a torre, tempo de quadro e legibilidade. Validar a satisfação de eliminar grupos, relevância das classes, decisões de timing das cartas e ausência de saturação permanente ou trivialização dos desafios. Reavaliar geração de energia e demais recompensas por morte para evitar snowball decorrente da nova escala, sem antecipar alterações econômicas. Quantidades, multiplicadores, cronogramas e limites de spawn serão definidos em etapa própria. Nenhuma mudança de runtime autorizada nesta documentação.

### 11.9 Global Mastery — separação obrigatória de responsabilidades

A Mastery Tree global é exclusivamente destinada a capacidades sistêmicas do jogador e ao desenvolvimento da torre. É proibido incluir melhorias permanentes de atributos, poder, ataques, habilidades, cooldowns ou desbloqueios de habilidades dos heróis nessa árvore, inclusive bônus coletivos aplicados diretamente a todos os heróis. Toda melhoria permanente de herói pertence à tela Heroes e à progressão individual por Class Souls e Mastery Rank (seções 11.3–11.5). Esta separação não elimina a progressão temporária durante a partida nem os efeitos de cartas sobre heróis.

Pilares aprovados da Global Mastery:

| Pilar | Responsabilidade |
|---|---|
| Hand Capacity | Aumentar o limite de cartas na mão, inicialmente 3. |
| Energy Capacity | Aumentar o limite de pontos de energia, inicialmente 3. |
| Energy Efficiency | Reduzir a quantidade de recurso de combate necessária para gerar um ponto de energia. |
| Tower Mastery | Única via de aprimoramento permanente da torre. |

Outras melhorias globais relacionadas a cartas, energia e tempos sistêmicos (por exemplo, intervalo de Draft) podem ser avaliadas, desde que não aprimorem diretamente heróis ou suas habilidades. Categorias adicionais, níveis, custos, valores, evolução visual da torre e efeitos temporários de cartas sobre a torre permanecem sujeitos a definição. Não interpretar a exclusividade de aprimoramento permanente como autorização para remover efeitos temporários legados.

A árvore existente deverá ser revisada para respeitar essa separação na futura expansão. Preservar o runtime, os saves e os benefícios legados até autorização explícita de substituição e migração. Não transferir automaticamente níveis ou recursos entre sistemas.

### 11.10 Protótipo da nova Global Mastery

Direção aprovada: reconstruir a árvore conceitualmente, sem copiar a estrutura legada; intercalar melhorias de mão, energia, eficiência de Essence e torre em uma constelação conectada, evitando linhas exclusivamente dedicadas a um único atributo. O HTML demonstra rotas alternativas, conexões convergentes, estados bloqueado/disponível/adquirido, inspeção e compra simulada. Nenhuma conexão deve cruzar outra ou atravessar um nó. Topologia, regra de acesso por qualquer vizinho adquirido, custos, efeitos, limites finais e saldo de teste são propostas para avaliação visual e funcional, não especificações aprovadas. Essence é o recurso obtido dos inimigos para preencher a barra de energia, não uma moeda permanente de compra de masteries; moeda permanente ainda a definir.

### 11.11 Objetivo da campanha e requisitos de chefes — decisão aprovada

Derrotar todos os chefes do World Map constitui o objetivo principal do jogo. Cada chefe possui um requisito configurável de capacidade máxima de energia (minimum_max_energy). Um jogador com capacidade máxima 3 não pode enfrentar um chefe cujo requisito seja 5, mesmo que tenha concluído o caminho até ele. A capacidade máxima permanente é distinta do saldo de energia durante a partida; o requisito não representa pagamento de energia. A Global Mastery é a via de ampliação dessa capacidade. A condição energética é necessária, não substitui requisitos de acesso por conexões ou outros requisitos futuros aprovados.

Exibir requisito e estado de bloqueio na inspeção do chefe; validar antes de iniciar o confronto, não após a vitória. Registrar chefes derrotados de forma persistente por ID e derivar progresso do objetivo, sem duplicar contagem em repetições. Quantidade definitiva de chefes, valores individuais, recompensas e comportamento após derrotar todos permanecem pendentes. O HTML demonstra 28 chefes com requisitos ilustrativos derivados da distância ao centro e atualização conforme compras de Energy Capacity; não define balanceamento nem simula conclusão real de fases.

Validação futura: capacidade abaixo, igual e acima do requisito; saldo de energia não interfere no acesso; caminho bloqueado continua bloqueado mesmo com capacidade suficiente; persistência e contagem única de chefes; garantir rotas e recursos suficientes para alcançar todos os requisitos sem depender de recompensas inacessíveis.

### 11.12 Relics — personalização horizontal de gameplay

Direção aprovada para a expansão: relíquias modificam regras, condições e escolhas da partida, não são uma segunda árvore de atributos. Heroes desenvolve heróis; Global Mastery desenvolve capacidades permanentes e torre; Collection amplia ferramentas; Relics define estilos de jogo. Priorizar efeitos compreensíveis, especialização situacional e contrapartidas quando necessárias. Não prometer ausência de meta; testar diversidade de builds em fases distintas.

**Nomenclatura de interface (EN / PT-BR):** Card Selection / Seleção de Cartas; Next Selection / Próxima Seleção; Selection Interval / Intervalo de Seleção; Hand Capacity / Capacidade da Mão; Energy / Energia; Essence / Essência; Max Energy / Energia Máxima; Relics / Relíquias. CardDraft pode permanecer como identificador técnico interno. Preferir frases de benefício direto: “Choose from 4 cards instead of 3” / “Escolha entre 4 cartas em vez de 3”. Evitar jargão Draft na interface.

**Aquisição e equipamento:** todos os chefes concedem uma relíquia exclusiva garantida na primeira vitória. Relic Trials são nós especiais da constelação, com desafios temáticos e relíquias garantidas. Exemplos: Trial of the Empty Throne (mão reduzida), Trial of the Broken Crown (torre sem ataque), Trial of the Crimson Compass (hordas multidirecionais), Trial of the Abyss (geração energética reduzida), Trial of the Last Covenant (recursos iniciais limitados). Desbloqueio permanente, sem duplicatas, níveis, moeda própria ou hierarquia absoluta de raridade. Proposta de três espaços de equipamento, seleção antes da partida, sem troca durante o combate. Galeria com descobertas/desconhecidas, detalhes, origem e espaços equipados; presets futuros opcionais. Quantidade final e associação individual a chefes/fases pendentes: 24 conceitos não bastam para 28 chefes demonstrativos mais Trials; não reutilizar recompensa exclusiva para fechar essa lacuna.

**Catálogo conceitual bilíngue:** nomes, efeitos e números abaixo são baseline de design para refinamento e balanceamento, não parâmetros de produção. Categorias organizam o design, sem obrigatoriedade de exposição ao jogador.

#### Arcane Relics / Relíquias Arcanas
Cartas e combinações.

| Relíquia | EN | PT-BR |
|---|---|---|
| Mirror of Echoes | Your first offensive card every 60 seconds strikes twice. | Sua primeira carta ofensiva a cada 60 segundos atinge duas vezes. |
| Hourglass of Fate | Playing a card costing 3 or more Energy brings your next selection 5 seconds closer. | Usar uma carta de custo 3 ou superior antecipa a próxima seleção em 5 segundos. |
| Forbidden Grimoire | Choose from 4 cards instead of 3. Hold 1 fewer card. | Escolha entre 4 cartas em vez de 3. Armazene 1 carta a menos. |
| Ashen Quill | Every 5 cards played grants an extra card selection. | A cada 5 cartas utilizadas, receba uma seleção extra. |
| Seal of Patience | Offensive cards held for 30 seconds affect a larger area. | Cartas ofensivas guardadas por 30 segundos afetam uma área maior. |
| Twin Sigil | After playing a support card, your next offensive card costs 1 less Energy. | Após usar uma carta de suporte, sua próxima carta ofensiva custa 1 Energia a menos. |

#### Essence Relics / Relíquias de Essência
Gestão de energia.

| Relíquia | EN | PT-BR |
|---|---|---|
| Heart of the Abyss | Gain 2 extra Energy capacity in battle, but require 25% more Essence. | Ganhe 2 de Energia máxima em batalha, mas necessite de 25% mais Essência. |
| Shattered Chalice | Spending your last Energy Point restores 5 Essence. | Gastar seu último ponto de Energia concede 5 de Essência. |
| Soul Prism | Store up to 1 extra Energy Point while your Energy is full. | Armazene até 1 ponto extra de Energia enquanto sua reserva estiver cheia. |
| Ember Crown | Your first card in each battle is free. | Sua primeira carta de cada batalha é gratuita. |
| Cursed Lantern | Gain twice as much Essence while the Tower is below 25% health. | Receba o dobro de Essência enquanto a Torre estiver abaixo de 25% de vida. |
| Obsidian Vessel | Enemies defeated by offensive cards grant extra Essence. | Inimigos derrotados por cartas ofensivas concedem Essência adicional. |

#### Battlefield Relics / Relíquias de Batalha
Posicionamento e defesa.

| Relíquia | EN | PT-BR |
|---|---|---|
| Crimson Compass | Moving a hero creates an explosion at their destination. 15-second cooldown per hero. | Mover um herói cria uma explosão em seu destino. Recarga de 15 segundos por herói. |
| Banner of Brotherhood | Recruiting a hero creates a temporary protective zone. | Recrutar um herói cria uma área temporária de proteção. |
| Warden's Oath | Prevents the Tower's destruction once per battle. | Impede a destruição da Torre uma vez por batalha. |
| Mark of Ruin | Offensive cards affect a larger area when played far from the Tower. | Cartas ofensivas afetam uma área maior quando utilizadas longe da Torre. |
| Sacred Bell | Playing a support card damages enemies near the Tower. | Utilizar uma carta de suporte causa dano aos inimigos próximos à Torre. |
| Broken Crown | The Tower cannot attack. Choose new cards 25% faster. | A Torre não pode atacar. Escolha novas cartas 25% mais rápido. |

#### Forbidden Relics / Relíquias Proibidas
Risco e regras alternativas.

| Relíquia | EN | PT-BR |
|---|---|---|
| Blood Pact | Once per battle, pay missing Energy with Tower health. | Uma vez por batalha, pague a Energia faltante com vida da Torre. |
| Relentless Hourglass | Choose cards 25% faster, but enemy hordes arrive faster. | Escolha cartas 25% mais rápido, mas as hordas chegam mais rapidamente. |
| Empty Throne | Gain 50% more Essence while your hand is empty. | Receba 50% mais Essência enquanto sua mão estiver vazia. |
| The Last Covenant | When your last hero dies, receive a recruitment card. Once per battle. | Quando seu último herói morrer, receba uma carta de recrutamento. Uma vez por batalha. |
| Chaos Codex | Each card selection includes an additional random eligible card. | Cada seleção inclui uma carta elegível aleatória adicional. |
| Eternal Hourglass | Your next card selection continues charging while your hand is full. | A próxima seleção de cartas continua carregando enquanto sua mão estiver cheia. |

#### Combinações emergentes

| Build | Relíquias | Estilo |
|---|---|---|
| Card Storm | Hourglass of Fate + Ashen Quill + Empty Throne | Utilização constante de cartas. |
| Arcane Master | Mirror of Echoes + Twin Sigil + Obsidian Vessel | Combinar suporte e ataque. |
| Patient Strategist | Soul Prism + Seal of Patience + Eternal Hourglass | Acumular recursos e aguardar. |
| Battle Commander | Crimson Compass + Banner of Brotherhood + Mark of Ruin | Recrutar e reposicionar heróis. |
| Last Bastion | Warden's Oath + Sacred Bell + Cursed Lantern | Resistir a situações críticas. |
| Energy Overlord | Heart of the Abyss + Shattered Chalice + Soul Prism | Administrar reservas energéticas. |
| Blood Ritual | Blood Pact + Broken Crown + Relentless Hourglass | Assumir riscos para usar mais cartas. |
| Wild Magic | Chaos Codex + Forbidden Grimoire + Ashen Quill | Maximizar possibilidades de escolha. |

Não constituem classes ou builds obrigatórias. O jogador combina livremente relíquias desbloqueadas.

#### Restrições, detalhes pendentes e validação

- Descrições de uma ou duas frases, feedback visual de ativação, condições legíveis e efeitos previsíveis. Relíquias iniciais devem continuar úteis no fim da campanha.
- Mirror of Echoes: repetição não dispara novamente relíquias; definir semântica de repetição e alvos. Hourglass of Fate: antecipação não cria seleções recursivas. Ashen Quill: definir comportamento com mão cheia; preservar limite. Twin Sigil: desconto não acumulável, custo mínimo 1. Seal of Patience e Mark of Ruin: definir multiplicador, distância e cartas compatíveis.
- Soul Prism: reserva limitada e visualmente distinta; não altera requisito permanente de chefe. Heart of the Abyss: capacidade temporária e custo de conversão configurável. Ember Crown: gratuidade não contorna capacidade máxima. Shattered Chalice e Obsidian Vessel: limitar ciclos e ganho por carta; definir quantidade extra. Cursed Lantern: validar limiar de vida.
- Crimson Compass: ativação por reposicionamento concluído, preservar recovery de 0,5 s; definir dano/área. Banner of Brotherhood: definir duração, área e proteção. Warden's Oath: definir vida após prevenção e eventual janela de proteção. Sacred Bell: onda de dano, não repulsão nem status negativo nos inimigos comuns. Broken Crown: validar início viável sem ataque da torre.
- Blood Pact: definir conversão vida/energia e limite seguro; não contornar capacidade máxima. Relentless Hourglass: calibrar cadência de hordas sem quebrar fase. Empty Throne: validar transição de mão vazia. The Last Covenant: definir entrega quando mão cheia e elegibilidade de recrutamento. Chaos Codex: diferenciar de Forbidden Grimoire; respeitar restrições da fase. Eternal Hourglass: exceção à pausa da seleção com mão cheia, no máximo uma oportunidade pendente; não exceder capacidade da mão.
- Nenhuma relíquia temporária satisfaz minimum_max_energy de chefe; validar acesso com capacidade permanente antes da partida.
- Arquitetura proposta: definições orientadas a dados, IDs estáveis, localização EN/PT-BR com fallback EN, inventário persistente e equipamento validado antes da partida; eventos centralizados CardPlayed, DraftGenerated, EnergySpent, EssenceGained, HeroRepositioned, HeroRecruited, TowerDamaged. Evitar polling por inimigo, cadeias recursivas, status negativos comuns e alocações desnecessárias. Preservar Lightweight Enemy System, E11/E08.1 e lógica compartilhada Hero Lab/partida.
- Testar combinações, limites, mão cheia, energia cheia, ativação única, restrições de fase, persistência isolada, ausência de ciclos infinitos e desempenho em alta densidade. Valores finais, ordem de resolução, arredondamento, efeitos ainda indefinidos e mapeamento de recompensas exigem especificação posterior. Nenhuma migração ou implementação de runtime autorizada.

### 11.13 Bestiary — Enemy Mastery (direção aprovada)

O Bestiary oferece progressão passiva permanente por tipo individual de inimigo, incentivando farm direcionado e exploração de fases com determinada composição de hordas. Não há famílias, relíquias de caça, moedas, compras, missões aceitas manualmente ou requisito de domínio para concluir a campanha. Chefes mantêm suas recompensas e objetivo próprios; não integram esta proposta de farm de inimigos comuns.

**Descoberta e domínio:** cada espécie tem ID estável, estado descoberto e contador acumulado de eliminações elegíveis. Descoberta na primeira eliminação; três níveis cumulativos, independentes por espécie. Referência inicial:

| Estado | EN | PT-BR | Eliminações |
|---|---|---|---:|
| Descoberta | Discovered | Descoberto | 1 |
| I | Studied | Estudado | 100 |
| II | Hunted | Caçado | 250 |
| III | Mastered | Dominado | 500 |

Limiares configuráveis por espécie, estritamente crescentes e proporcionais à frequência de aparição; criaturas raras devem exigir menos eliminações quando necessário. Rank III completa o domínio; contador pode continuar para estatística, sem novas recompensas. Eliminações anteriores não são consumidas ao subir de rank.

**Recompensas:** três bônus passivos permanentes, automáticos, cumulativos, únicos por espécie/rank, visíveis antes de conquistados após descoberta. Preferir um mesmo atributo nos três ranks, relacionado à identidade do inimigo. Aplicáveis em qualquer fase, não apenas contra a espécie dominada. Categorias Tower (vida, dano, velocidade, alcance), Cards (intervalo de seleção, área, dano, eficiência de Essência), Heroes (vida, ataque, velocidade, poder de habilidade). Exceção explícita às seções 11.3–11.5 e 11.9: Heroes continua única tela de compras de melhorias individuais; Global Mastery continua única árvore de compras de melhorias da torre e capacidades sistêmicas; Bestiary pode conceder pequenos bônus passivos coletivos de coleção a heróis, torre e cartas, sem compras ou desbloqueio de habilidades. Não adicionar upgrades de heróis à Global Mastery.

| Exemplo | Atributo EN / PT-BR | I | II | III | Total |
|---|---|---:|---:|---:|---:|
| Skeleton Warrior | Tower Health / Vida da torre | +0,5% | +0,5% | +1% | +2% |
| Orc Warrior | Hero Attack / Ataque dos heróis | +0,5% | +0,5% | +1% | +2% |
| Goblin Warrior | Hero Attack Speed / Velocidade de ataque dos heróis | +0,5% | +0,5% | +1% | +2% |
| Skeleton Mage (conceitual) | Hero Skill Power / Poder das habilidades | +0,5% | +0,5% | +1% | +2% |
| Orc Mage (conceitual) | Offensive Card Damage / Dano de cartas ofensivas | +0,5% | +0,5% | +1% | +2% |
| Goblin Mage | Selection Interval / Intervalo de seleção | −0,5% | −0,5% | −1% | −2% |

Skeleton Mage e Orc Mage são exemplos da discussão, não autorização para criar espécies; mapear efeitos ao catálogo oficial existente. Valores ilustrativos, não balanceamento final.

**Orçamento global ilustrativo de poder:** ataque dos heróis +10%; vida +10%; velocidade +5%; poder de habilidade +10%; vida da torre +15%; dano da torre +10%; dano de cartas +10%; área de cartas +5%; intervalo de seleção −5%; eficiência de Essência +5%. Distribuir previamente o orçamento entre todas as espécies; não aplicar teto que invalide recompensa prometida. Alcance e velocidade da torre também são opções, com orçamento ainda a definir. Validar composição com Hero Mastery, Global Mastery, cartas e relíquias; definir fórmula, arredondamento e ordem de resolução antes da implementação. Eficiência deve reduzir custo de conversão de Essência, não alterar capacidade permanente. Preservar cadências independentes e recovery de movimento.

**Interface:** lista esquerda de criaturas, ícones, rank e silhuetas para desconhecidas; centro com sprite animada, nome, descrição, atributos e comportamento; direita com contador, progresso até próximo marco, três recompensas e bônus total conquistado. Sem filtros de famílias. Exibir progresso geral de descobertas e domínio. Find on Map / Localizar no Mapa destaca fases conhecidas cuja configuração inclui a espécie; não revela conteúdo bloqueado nem altera regras de acesso. Dados derivados das definições de encontros, não de associações manuais duplicadas.

**Persistência e processamento:** proposta de EnemyMasteryDefinition (enemy_id, thresholds[3], reward_stat_id, reward_values[3], localization keys); perfil guarda contadores por ID, rank e bônus derivados dos limiares, evitando duplicação de concessões. Agregar eventos de morte elegível por espécie durante a partida, consolidar de forma idempotente por ID de partida em encerramento normal, vitória ou derrota; definir política de abandono/crash antes da implementação. Contabilizar mortes reais de inimigos comuns independentemente da fonte de dano legítima, uma vez por entidade; excluir unidades aliadas, invocações artificiais exploráveis, testes e mortes administrativas. Não executar polling, gravação por morte ou lógica adicional por inimigo. Resolver bônus centralmente, recalcular em mudanças de rank e carregar snapshot no início da próxima partida (proposta técnica para evitar alterações de atributos no meio do combate). Feedback de marco conquistado no resultado da partida, sem interromper combate. Localização EN/PT-BR com fallback EN. Preservar saves e runtime até migração autorizada.

**Aceite futuro:** testar descoberta, limiares imediatamente abaixo/igual/acima, salto de múltiplos ranks, contagem após derrota, repetição sem duplicar recompensa, isolamento de espécies, exclusão de mortes inválidas, persistência/recarregamento, composição de bônus, mapa respeitando acesso, legibilidade em resoluções menores e custo de processamento sob alta densidade. Usar perfis isolados. O HTML é demonstração de interface com contadores e recompensas ilustrativos, não valida combate nem persistência.

### 11.14 Battle Preparation — composição de classes e conjunto de cartas (direção aprovada)

A preparação conecta World Map, Heroes, Collection, Relics e Global Mastery. Fases normais e chefes permitem livre escolha entre classes permanentemente desbloqueadas; não há modalidade Restricted Stage nem restrições arbitrárias de classe. Somente Hero Trials podem exigir uma classe específica, com regras próprias explicitadas antes de entrar. Não bloquear o caminho de desbloqueio de uma classe exigindo que ela já esteja desbloqueada; disponibilização temporária em Trial é possibilidade a definir.

**Hero Roster:** selecionar três classes distintas dentre as desbloqueadas. Escolher uma delas como Starting Hero / Herói inicial; começa a batalha no nível inicial da partida, com progressão permanente e habilidades efetivamente desbloqueadas. As outras duas classes podem ser recrutadas por cartas durante a batalha; a carta da classe inicial permite evolução ou ressurreição conforme seu estado. Máximo de três heróis simultâneos, um por classe, conforme seção 11.15. Para início de campanha com menos de três classes disponíveis, definir onboarding ou permitir composição reduzida; não criar bloqueio circular. Hero Trials exigem presença da classe indicada, sem impor outras classes salvo futura autorização.

**Card Pool / Conjunto de Cartas:** união automática das cartas descobertas das três classes escolhidas, aproximadamente cinco por classe, total potencial de 15. Não há Deck Builder manual nesta versão. Cartas desconhecidas não entram nas seleções. Cartas de recrutamento das classes participantes devem integrar o conjunto e possuir rota de desbloqueio viável; não oferecer recrutamento de classe fora do roster. A seleção periódica oferece três opções elegíveis, jogador escolhe uma para a mão; timer avança somente com espaço disponível, salvo exceções de relíquias aprovadas. Energia e capacidade de mão seguem Global Mastery. Não confundir 15 cartas potenciais do catálogo com cartas simultâneas na mão ou quantidade máxima de usos. Regras de repetição, pesos, opções quando menos de três elegíveis, garantias de recrutamento e efeitos de relíquias sobre seleção exigem especificação posterior. Evitar diluição prejudicial por novas descobertas e garantir oportunidades de recrutamento sem exceder limite de unidades.

**Relics:** equipamento realizado exclusivamente na tela Relics fora da preparação. Battle Preparation apresenta os três espaços e efeitos equipados em modo somente leitura; não permite equipar, remover ou trocar. Configuração efetiva deve ser validada ao entrar na fase. A capacidade permanente de energia, não bônus temporário de relíquias, satisfaz requisitos de chefes.

**Informações da fase:** nome, cenário, dificuldade, objetivo, inimigos predominantes, recompensas, condições especiais, requisito permanente de energia quando aplicável e exigência de classe somente em Hero Trials. Não revelar cronograma exato das hordas. Informações derivadas da definição da fase; não inventar atributos de fases ainda não especificadas.

**Interface:** três áreas: esquerda com resumo da fase e recompensas; centro com seleção de três classes, estado bloqueado, destaque do herói inicial e acesso a informações de classe; direita com Card Pool compacto (ícone, nome e tooltip de efeito/custo quando definido), relíquias somente leitura, capacidade de mão e energia, validação e Enter Battle / Entrar na Batalha. Memorizar última composição válida e herói inicial, revalidando ao trocar fase, perfil ou desbloqueios. Hero Trial indica classe obrigatória e impede confirmação sem ela. Preparação não inicia combate até confirmação. Protótipo demonstra estados e composição, não inicia runtime.

**Exemplos de builds:** Iron Fortress (Guardian, Knight, Cleric); Arcane Destruction (Mage, Fire Mage, Alchemist); Undead Legion (Necromancer, Bard, Cleric); Deadly Precision (Archer, Assassin, Lancer); Divine Crusade (Paladin, Cleric, Knight); Savage Assault (Barbarian, Lancer, Bard); Wildfire (Druid, Fire Mage, Alchemist). Exemplos não obrigatórios, sinergias a validar. Com 14 classes desbloqueadas existem 364 combinações não ordenadas de três classes.

**Arquitetura proposta:** StageDefinition com tipo, informações, inimigos, recompensas, minimum_max_energy e required_hero_id opcional exclusivo de Trial; BattlePreparationState com stage_id, roster_ids distintos e starting_hero_id pertencente ao roster. Resolver Card Pool por IDs de classe e coleção desbloqueada, deduplicar IDs, validar elegibilidade, obter snapshot de relíquias e atributos permanentes na confirmação. Persistir última configuração por perfil, não duplicar inventário nem modificar saves reais em testes. Usar localização EN/PT-BR, fallback EN. Preservar lógica compartilhada de combate e cadências independentes.

**Aceite futuro:** testar três classes distintas, seleção/desmarcação, classe bloqueada, herói inicial pertencente ao roster, fase normal sem restrição, Trial com/sem classe exigida, conjunto de cartas descobertas sem classes externas, recrutamento viável, relíquias somente leitura, requisito energético permanente, restauração/revalidação da última configuração, perfis isolados e resoluções menores. Pendências: composição inicial com poucas classes, custos e detalhes de recrutamento/evolução/ressurreição (seção 11.15), seleção de cartas, objetivos/duração das fases e balanceamento. Nenhuma alteração de runtime autorizada.

### 11.15 Heróis únicos, evolução e ressurreição em batalha — decisão aprovada

A identidade de combate é de poucos heróis poderosos contra hordas numerosas, com alta resistência individual, impacto visual, posicionamento tático e mortalidade ocasional e significativa. Não tratar heróis como unidades descartáveis.

- Battle Preparation seleciona três classes distintas; uma começa a batalha no nível 1. Máximo de três heróis simultâneos, um por classe selecionada. Não permitir duplicatas vivas da mesma classe. Necromancer permanece a única classe autorizada a invocar unidades auxiliares; estas não são heróis nem ocupam os três espaços de classe.
- Cada herói evolui temporariamente do nível 1 ao 5 na partida, independentemente do Mastery Rank permanente. Aumentos de atributos devem ser perceptíveis, respeitar identidade de classe e ter feedback audiovisual. Habilidades permanentes desbloqueadas continuam regidas por Hero Mastery.
- A carta de herói é contextual, mantendo um único ID por classe no Card Pool potencial de 15 cartas. Seu efeito depende do estado atual da classe:

| Estado | Ação EN / PT-BR | Resultado |
|---|---|---|
| Nunca recrutado | Recruit / Recrutar | Entra no nível 1 |
| Vivo, nível 1–4 | Upgrade / Evoluir | Avança um nível |
| Morto | Revive / Ressuscitar | Retorna mantendo o nível conquistado |
| Vivo, nível 5 | Indisponível para novas seleções | Não cria duplicata nem nível adicional |

Exemplos de título: Recruit Knight / Recrutar Cavaleiro; Upgrade Knight / Evoluir Cavaleiro; Revive Knight / Ressuscitar Cavaleiro. Atualizar título, descrição e elegibilidade conforme estado; validar novamente na utilização. Recrutamento, evolução e ressurreição consomem energia conforme custo configurável. Não existe ressurreição automática como regra base. Morte não reduz nível; a perda temporária do herói, necessidade de obter a carta e gasto de energia são consequências estratégicas. Destruição da torre permanece condição central de derrota.

**Balanceamento e pendências:** ajustar vida, resistência, dano, área, frequência e progressão das hordas em conjunto, sem homogeneizar classes. Evitar mortes recorrentes e composição máxima precoce que esvazie a progressão. Definir custos por ação, vida ao ressuscitar, efeito da evolução sobre HP atual, destino de cartas já na mão quando a classe chega ao nível máximo, garantias de oferta de recrutamento/ressurreição e interação com relíquias (incluindo The Last Covenant). Não considerar esses detalhes aprovados numericamente. Preservar recovery de movimento de 0,5 s, cadências independentes, Lightweight Enemy System e meta de desempenho sujeita a validação.

**Arquitetura proposta:** estado por classe no run (não recrutado, vivo, morto; nível 1–5 quando recrutado), referência única à unidade viva, resolução contextual da carta no momento da utilização e validação atômica de energia/estado. Não duplicar definições de cartas nem alterar progressão permanente em razão da morte. Usar localização EN/PT-BR e lógica compartilhada entre Hero Lab e partida.

**Aceite futuro:** verificar início com um herói, recrutamento das duas classes restantes, impossibilidade de duplicatas e quarta classe, evolução até nível 5, exclusão de novas ofertas quando vivo no máximo, morte e retorno com nível preservado, atualização contextual das cartas, validação de energia e ausência de consumo em ação inválida, invocações do Necromancer independentes dos espaços de herói, derrota por destruição da torre e desempenho em alta densidade. Testes com perfis isolados. Nenhuma implementação ou migração de runtime autorizada.

### 11.16 World Map — revelação progressiva da constelação (decisão aprovada)

Os 14 territórios de heróis permanecem identificáveis desde o início pelas marcações de fundo e sprites de classe, oferecendo orientação estratégica sem revelar a topologia completa. Apenas o ponto inicial e suas opções de fases iniciais são visíveis em um perfil novo. Os demais nós e conexões permanecem ocultos até serem descobertos pela progressão.

- Ao concluir uma fase com vitória, revelar todos os nós diretamente conectados a ela e as respectivas conexões. Não revelar recursivamente os vizinhos dos nós recém-descobertos.
- Manter visíveis os nós já descobertos e concluídos, permitindo explorar qualquer ramificação acessível; não exigir retorno físico ao último nó concluído.
- Derrota, abandono, seleção de nó ou simples inspeção de região não revelam novos nós.
- Separar descoberta de elegibilidade: um nó descoberto pode permanecer bloqueado por requisito adicional (por exemplo, capacidade permanente de energia para um chefe). Exibir o requisito somente após a descoberta.
- Nós ocultos não exibem ícones, silhuetas, conexões, nomes, recompensas, tooltips ou alvos clicáveis. Zoom, pan e Find on Map do Bestiary não devem revelar conteúdo oculto. As marcações territoriais continuam visíveis.
- A topologia permanece predefinida e não linear; revelação não implica geração procedural. O jogador conhece a direção geral de uma classe, mas descobre fases, chefes, trials e recompensas ao avançar.

**Arquitetura proposta:** derivar o conjunto revelado da união dos nós iniciais, nós concluídos e vizinhos diretos dos nós concluídos, usando IDs estáveis e a definição do grafo. Separar estados Hidden, Discovered/Locked, Available e Completed; Selected é estado de interface. Persistir conclusões por perfil e validar requisitos de acesso independentemente da apresentação. Renderizar apenas nós revelados e conexões autorizadas; não alterar a topologia ao descobrir conteúdo.

**Aceite futuro:** perfil novo mostra territórios e somente opções iniciais; primeira vitória revela exatamente a fronteira adjacente; derrota não revela; múltiplas ramificações preservam descobertas; recarregar perfil mantém revelação; chefes descobertos respeitam requisitos; zoom, pan, inspeção e Bestiary não expõem nós ocultos. O HTML atual de mapa completo é uma demonstração de topologia, não a experiência final do jogador. Nenhuma alteração de runtime autorizada.

### 11.17 Hero Souls — aquisição por participação em vitórias (decisão aprovada)

Hero Souls específicas de cada classe são obtidas exclusivamente pela participação efetiva do herói em uma fase concluída com vitória, independentemente do território. Cada classe participante recebe uma pequena quantidade de suas próprias Souls, destinada às melhorias individuais da seção 11.4. Não conceder Souls de classes apenas selecionadas na preparação que nunca entraram em combate. Derrota ou abandono não concede Hero Souls. Esta decisão substitui a aquisição vinculada ao território da classe; territórios continuam relevantes para desbloqueios, packs e exploração.

A quantidade por vitória permanece indefinida. Recomendações ainda não aprovadas: recompensa igual entre participantes, sem dependência de dano ou eliminações; elegibilidade de heróis que participaram mas morreram antes da vitória; recompensas recorrentes em fases repetidas e escala por dificuldade. Não fixar valores nem alterar os custos existentes nesta etapa. O Bestiary mantém sua regra independente de contagem de eliminações inclusive em derrotas.

Arquitetura proposta: registrar IDs distintos das classes que efetivamente entraram na arena durante a partida; resolver elegibilidade no resultado, conceder somente em vitória e persistir de forma atômica e idempotente por ID de partida. Exibir recompensas por classe na tela de vitória. Testar vitória com um, dois ou três participantes, classe selecionada mas não recrutada, derrota, abandono e ausência de concessão duplicada. Casos de morte e repetição dependem das decisões pendentes. Nenhuma alteração de runtime ou migração autorizada.

## 12. Próximo gate
Validar este documento conceitual antes de atualizar o Master GDD, definir especificações detalhadas ou elaborar etapas de implementação. Preservar o jogo atual até autorização explícita.

# Ashen Souls — Design técnico da expansão

**Aceite visual — 19/12/2026:** [Field Skills Lab](https://codex-game-studio.vercel.app/ashen-souls/field-skills/) aprovado pelo desenvolvedor. [Catálogo técnico consolidado](https://github.com/patrck-dev/ashen-souls-v2/blob/main/docs/thematic-card-field-skills.md) substitui propostas anteriores de conteúdo visual. 70 cartas atuais; cinco por classe não é exigência futura. Balanceamento, IDs/desbloqueios, integração e testes Godot pendentes; nenhum avanço operacional ou migração autorizado por este aceite.


**Ashen Souls V2 · Documento técnico canônico** · Atualização de 19/12/2026. Direção conceitual consolidada; implementação incremental no novo projeto Godot. Este documento substitui as propostas incompatíveis da V1, mas não migra código ou saves. Valores ilustrativos não são balanceamento final.

**Documentos V2:** [GDD visual](gdd.html) · [Plano operacional](https://github.com/patrck-dev/ashen-souls-v2/blob/main/docs/development-plan.md) · [Protótipo das telas](screens.html) · [Experiência guiada](guided-experience.html). **Runtime:** https://github.com/patrck-dev/ashen-souls-v2 . A V1 permanece preservada.

## 1. Visão, identidade e ciclo central

Horde Defense Roguelite single-player para PC, Godot, pixel art 2D dark medieval fantasy. Cinco pilares: Horde Combat (alta densidade), Tactical Command (posicionamento e proteção), Card Strategy (energia e timing), Dynamic Builds (recrutamento durante a partida), Constellation Progression (exploração e coleção). Objetivo principal: derrotar todos os chefes.

Escolher fase descoberta → iniciar com protagonista → combater, gerar energia e selecionar cartas → recrutar até dois aliados únicos → evoluir e proteger a composição → vencer → conquistar recompensas e revelar vizinhos → desenvolver coleção, heróis, torre e sistemas → explorar novamente.

Classes têm poder-base comparável e especialidades distintas, não uma hierarquia de raridade ou ordem de desbloqueio. Progressão horizontal por classes, composições e relíquias; vertical por potencial das cartas, Hero Mastery, Global Mastery e Bestiary; dificuldade cresce em intensidade e complexidade; domínio do jogador cresce por aprendizagem. Não adicionar sistemas que não contribuam para os pilares.

## 2. World Map e progressão da campanha

Constelação orgânica predefinida, não procedural, expandindo do centro às extremidades. 14 classes × 5 Hero Stages = 70 fases convencionais, além de chefes e Relic Trials em quantidade a definir. Eliminar territórios exclusivos e intercalar classes espacialmente. Cada classe possui exatamente uma fase em cada profundidade I–V; dificuldade crescente dentro de cada classe. Profundidades são lógicas, não anéis rígidos. Chefes intercalados em patamares crescentes, não necessariamente cinco chefes; quantidade e posições pendentes.

| Profundidade | Fases | Intenção | Recompensa de coleção na primeira vitória |
|---|---:|---|---|
| I | 14 | Fundamentos e descoberta | Nenhuma (Card I inicial) |
| II | 14 | Especialização | Card II |
| III | 14 | Coordenação | Card III |
| IV | 14 | Adaptação | Card IV |
| V | 14 | Domínio | Card V |

Todas concedem recompensas convencionais de vitória; quantidades pendentes. 56 desbloqueios permanentes sem duplicatas. A última carta de cada classe pertence à sua fase V. Não exigir fases anteriores da mesma classe. Chefes liberam profundidades sucessivas globalmente; não exigir conclusão global de toda uma profundidade. Vitória em fase II–V concede todas as cartas ainda ausentes até seu patamar, em ordem, sem duplicatas. Fases anteriores continuam disponíveis para recompensas convencionais. Topologia deve permitir caminhos alternativos, não cruzar conexões nem atravessar nós, e garantir acesso a todos os conteúdos e recursos necessários aos chefes. Validar grafo e ausência de bloqueios circulares antes de aprovar mapa definitivo.

### 2.1 Revelação progressiva
Perfil novo vê centro e algumas fases I conectadas. Demais nós, classes associadas e conexões ocultos; não há marcações territoriais de classes. Vitória revela apenas vizinhos diretos e respectivas conexões, nunca recursivamente. Derrota, abandono e inspeção não revelam. Descobertas persistem; qualquer ramificação acessível pode ser escolhida sem retorno físico. Hidden, Discovered/Locked, Available, Completed; Selected é estado de interface. Descoberta não equivale a elegibilidade. Zoom, pan, tooltips e Find on Map não expõem nós ocultos. Derivar revelação de nós iniciais, concluídos e vizinhos diretos; renderizar apenas conteúdo autorizado.

### 2.2 Interface
Pan/zoom, nós identificados por sprite/ícone de classe e numeral I–V; chefes destacados por caveira, Relic Trials diferenciados. Inspeção: classe, dificuldade, objetivo, inimigos predominantes, recompensa, requisitos e estado. Topologia e layout finais pendentes. HTML anterior de 303 nós/14 territórios é legado conceitual substituído pela demonstração de 70 fases; topologia final ainda pendente.

## 3. Fases, dificuldade e combate

Hero Stage determina protagonista obrigatório, nível 1 inicial. Não há seleção prévia de três classes. Boss Stage é exceção com escolha livre do protagonista. Hero Trials separados tornam-se redundantes e saem do escopo; Relic Trials permanecem, com regras específicas a definir.

Cada fase deve ensinar, explorar ou testar uma especialidade e apresentar identidade própria de hordas. Dificuldade fixa por fase, sem escalonamento automático pelo poder do perfil. Fases antigas mantêm dificuldade. Seis dimensões: volume, resistência, velocidade, distribuição, composição e pressão temporal. I fundamentos; II especialização; III coordenação; IV adaptação; V domínio. Usar catálogo existente e comportamentos leves, sem imunidades arbitrárias ou status negativos comuns. Aumentar complexidade antes de depender de inflação de HP. Garantir autonomia inicial inclusive para Cleric, Bard e Guardian; nenhuma composição deve ser universalmente superior ou inviável por puro azar.

Duração de referência para validação: I 3 min, II 4, III 5, IV 6, V 7; chefes 5–8 min. Total nominal de fases convencionais 350 min (5h50), sem repetições. Vitória ao concluir a última onda; critério de limpeza dos remanescentes, cronogramas e números pendentes. Destruição da torre é derrota central.

Threat Budget recomendado como ferramenta de autoria offline: soma de pesos configuráveis por espécie, complementada por cadência, distribuição, sobreposição e sinergias. Não representa equivalência matemática nem exige processamento por inimigo. Validar por taxa de vitória, vida restante da torre, mortes, eliminações, energia, cartas, reposicionamentos e tempo de quadro.

### 3.1 Controle tático e arena
Manter reposicionamento livre, sem slots fixos, patrulha automática ou dano por clique. Heróis combatem autonomamente; jogador posiciona, observa, planeja e intervém com cartas. Evitar microgerenciamento constante. Recovery de 0,5 s preservado. Formação emerge do posicionamento, sem presets obrigatórios.
### 3.1.1 Hero HP Regeneration — decisão aprovada em 19/12/2026

Adicionar à expansão o atributo **HP Regeneration / Regeneração de HP** dos heróis: recuperação automática, contínua, lenta e de baixa intensidade enquanto vivos, inclusive durante o combate. Os intervalos entre hordas devem permitir recuperar uma pequena parcela da vida e prolongar a sobrevivência, sem restaurar rapidamente a vida nem eliminar a pressão do combate. Não exige ação do jogador, não ressuscita heróis e não ultrapassa o HP máximo. Preservar a relevância das curas ativas, especialmente do Cleric, e das decisões de reposicionamento.

Taxa base, unidade (HP/s ou percentual de HP máximo/s), diferenciação entre classes e composição com modificadores permanecem pendentes de balanceamento. Integrar ao resolver central de atributos e compartilhar a lógica entre Hero Lab e partida. Validar recuperação durante combate e intervalos, limite de HP, morte, sobrevivência sob pressão e relevância da cura ativa. Não implica nova categoria de Mastery nem alteração de runtime nesta etapa.

### 3.2 Arena, HUD e distribuição das hordas — decisão aprovada

A mão de cartas ocupa a região inferior central da tela. Reposicionar a torre ligeiramente para baixo em relação ao enquadramento atual, mantendo-a como referência central da área de combate e preservando espaço útil para as cartas.

**Distribuição de spawn:** permitir exclusivamente as bordas superior, esquerda e direita, incluindo diagonais superiores. Proibir spawn por toda a borda inferior, inclusive diagonais inferiores. A restrição é de origem das hordas, não de movimentação dos inimigos já presentes na arena.

**Requisitos técnicos:** configurar setores de spawn e zona inferior de exclusão em função do enquadramento efetivo da arena e da área reservada à HUD, considerando resolução, proporção de tela e escala de interface. Evitar coordenadas fixas dependentes de uma única resolução. O deslocamento exato da torre, dimensões da exclusão e pesos de distribuição entre setores serão definidos na implementação e no balanceamento. Preservar o Lightweight Enemy System e evitar custo adicional por inimigo; preferir validar os pontos de geração no nível do spawner. Reutilizar a configuração nas fases, permitindo variações de composição e cadência sem violar a exclusão de toda a borda inferior.

**Critérios de aceite futuros:** verificar resoluções menores e proporções suportadas; torre e mão legíveis sem sobreposição indevida; nenhum spawn de horda pela borda inferior ou diagonais inferiores; entradas laterais e superiores válidas; manutenção do fluxo de combate e desempenho. Não alterar o runtime nesta etapa.

### 3.3 Combate de alta densidade e orquestração de hordas — decisão aprovada

A expansão deve transformar o ritmo de combate: substituir a predominância de entradas pequenas por grupos numerosos e coordenados, alternando entradas individuais e duplas, com grupos de heróis enfrentando grupos de inimigos. A referência de sensação é a satisfação de eliminar grandes hordas em Vampire Survivors, preservando a identidade de Ashen Souls: defesa da torre, heróis autônomos, reposicionamento e intervenção por cartas.

**Escala de combate:** aumentar substancialmente a quantidade simultânea de inimigos e o fluxo de entrada na arena, acompanhados por aumento substancial da capacidade ofensiva, efetividade e resistência dos heróis. Heróis devem conseguir eliminar vários inimigos em intervalos curtos, inclusive simultaneamente quando seu ataque ou habilidade comportar múltiplos alvos, e suportar confrontos intensos. Ampliar deliberadamente a capacidade multi-alvo dos ataques básicos, conforme a decisão abaixo, preservando identidades de classe e distinguindo geometrias de ataque, dano concentrado, proteção e suporte. Ajustar dano, vida, frequência, alcance, quantidade de alvos e composição de hordas conjuntamente; não compensar a densidade apenas inflando HP inimigo. Valores finais dependem de testes.

**Ataques básicos multi-alvo — decisão aprovada em 19/12/2026:** revisar os ataques básicos anteriormente limitados a um inimigo por execução para permitir que um único hit alcance múltiplos inimigos dentro de uma área coerente com o ataque. Reajustar animações, VFX e regiões de impacto para comunicar fielmente a cobertura real. O objetivo é sustentar hordas numerosas e grupos compactos, não apenas aumentar dano individual. Geometria, alcance, largura, limite de alvos (se necessário), dano por alvo e exceções por classe serão definidos em revisão própria; não presumir que todos os ataques tenham a mesma área. Cada inimigo elegível recebe no máximo um hit por execução básica, salvo comportamento explicitamente especificado. Preservar cadências independentes de ataque básico e habilidade especial, recovery de movimento, E11/E08.1 e Lightweight Enemy System. Reutilizar consultas espaciais e resolução de dano existentes quando possível; evitar processamento por quadro ou colisores persistentes por ataque. Validar correspondência entre animação e área efetiva, múltiplos alvos, ausência de dano duplicado, identidade de classe, geração de Essence e desempenho em alta densidade. Integrar à primeira etapa de combate da expansão; nenhuma alteração de runtime ou assets autorizada por este registro.

**Orquestração:** tratar a invasão como uma composição de entradas espaçadas por alguns segundos, alternando grupos individuais e entradas duplas sincronizadas. Exemplos: um grupo pela direita, outro pela esquerda após um intervalo, dois grupos pelo topo, um pela lateral, ou uma dupla pelas laterais opostas. Não gerar continuamente muitos grupos novos simultaneamente. Inimigos remanescentes podem coexistir com entradas posteriores; a quantidade de grupos ativos depende da eliminação e do balanceamento. Além dos grupos concentrados, usar Distributed Invasion: fluxos individuais de alto volume e cadências sobrepostas em diferentes setores; Concentrated Horde: grupo numeroso em uma direção; Combined Assault: múltiplos grupos e/ou fluxos simultâneos. Alternar e combinar padrões sem exigir todas as direções ao mesmo tempo. A sequência é configuração interna da fase, não informação exibida ao jogador. As setas e setores do HTML são exclusivamente explicativos. Somente a borda superior, incluindo diagonais superiores, e ambas as laterais são permitidas; toda a borda inferior e diagonais inferiores são proibidas. Alternar pressão, concentração e breves respiros sem retornar ao padrão dominante de inimigos isolados. Respeitar os setores e a exclusão de toda a borda inferior da seção 3.2.

**Identidade das fases:** cada fase deve possuir composição de hordas configurável e temática, incluindo concentrações de magos, demônios, esqueletos, orcs, goblins ou combinações coerentes com seu desafio. Os exemplos não autorizam novas espécies ou mecânicas fora do bestiário aprovado. Variar tamanho dos grupos, arquétipos, setores, intervalos, sincronização, sobreposição e intensidade ao longo da fase. Evitar que todas as fases sejam apenas a mesma sequência com números maiores.

**Direção técnica:** recomendar uma camada de configuração de encontros por fase sobre o spawner existente, com grupos e janelas de entrada orientados a dados; evitar lógica individual adicional para coordenar hordas. Preservar E11/E08.1 e o Lightweight Enemy System, cadências independentes e recovery de movimento. Usar efeitos de impacto e eliminação legíveis e eficientes sob alta densidade, evitando excesso de partículas, ruído visual e alocações por morte. A meta vigente de 500 inimigos comuns simultâneos a 60 FPS em combate completo permanece referência sujeita a validação quantitativa, não um limite novo aprovado nem garantia de desempenho. Aumentos além da capacidade validada exigem avaliação técnica.

**Balanceamento e aceite futuro:** testar cenários com poucos heróis (inclusive dois próximos da torre), grupos simultâneos de diferentes setores, fases temáticas e combate completo com cartas. Medir inimigos simultâneos, taxa de entrada e eliminação, sobrevivência dos heróis, pressão sobre a torre, tempo de quadro e legibilidade. Validar a satisfação de eliminar grupos, relevância das classes, decisões de timing das cartas e ausência de saturação permanente ou trivialização dos desafios. Reavaliar geração de energia e demais recompensas por morte para evitar snowball decorrente da nova escala, sem antecipar alterações econômicas. Quantidades, multiplicadores, cronogramas e limites de spawn serão definidos em etapa própria. Nenhuma mudança de runtime autorizada nesta documentação.


### 3.4 Wave Cycle, HUD e resultado — decisão aprovada em 19/12/2026

Redesenhar a HUD da expansão: energia no canto inferior esquerdo, mão de cartas no centro inferior, barra de progresso das ondas centralizada no topo. Não exibir contador de Ashes nem coletar Ashes durante a batalha. A barra tem um segmento por onda e divisórias entre segmentos; a primeira fase possui três ondas e duas divisórias. Quantidade e duração nas demais fases configuráveis. Preenchimento acompanha o progresso da onda atual, sem avançar durante o intervalo.

Ciclo: onda ativa (entradas de inimigos conforme configuração) → fim da onda (cessar novas entradas) → intervalo de recuperação de HP e Card Selection com três opções → escolher uma carta e armazenar na mão → próxima onda. Após a última onda, encerrar a batalha e apresentar resultado, sem seleção intermediária adicional. A regeneração passiva continua durante os intervalos; não depender da demora do jogador na escolha para obter cura ilimitada. Duração mínima/máxima do intervalo, política de inimigos remanescentes, relógio de seleção e mão cheia exigem definição antes da implementação. Relíquias e bônus que modificavam o intervalo periódico de cartas precisam de revisão, sem remoção automática.

Resultado: vitória ou derrota, tempo de jogo, quantidade de inimigos derrotados discriminada por espécie e recompensas efetivamente obtidas. Consolidar contadores elegíveis no Bestiary ao concluir a partida, de forma idempotente por ID de run, preservando a regra de contagem na derrota. Definir se tempo exibido inclui intervalos e escolhas. Nenhuma migração ou mudança de runtime autorizada.

## 4. Energia e mão
Essence / Essência obtida por eliminações, referência de 1 por inimigo comum, preenche Energy Bar; cada preenchimento gera 1 Energy Point. Energia é temporária e consumida por cartas. Capacidade inicial 3, mão inicial máxima 3; saldo inicial, limiar de conversão, excedente, relação com Soul Bar e Ashes pendentes. Global Mastery aumenta capacidade e eficiência. Validar snowball e recuperação quando taxa de eliminações baixa.

Card Selection ocorre nas transições entre ondas: três opções, escolher uma para a mão antes de iniciar a próxima onda. Substitui a seleção periódica por tempo ativo. Política de mão cheia e efeitos de relíquias que alteravam o timer precisam ser redefinidos. Mão inferior central, energia inferior esquerda, custo visível, hover, prévia de alvo/área, estado sem energia. Arrastar e soltar, validar antes de consumir, executar efeito e remover carta; cancelamento/drop inválido sem custo. Descarte, reciclagem, desaceleração, repetição e regras espaciais pendentes. Avaliar descarte gratuito sem recompensa para evitar bloqueio da mão.

## 5. Collection e progressão das cartas

Elenco: Alchemist, Archer, Assassin, Barbarian, Bard, Cleric, Druid, Fire Mage, Guardian, Knight, Lancer, Mage, Necromancer, Paladin. Todos disponíveis desde o início. Catálogo atual de cinco cartas temáticas por classe, 70 no total (quantidade igual por classe não é requisito futuro), 14 iniciais (Card I), 56 conquistáveis. Ordem fixa I→II→III→IV→V, sem packs, duplicatas ou Deck Builder. Cartas contextuais de herói são 14 definições separadas, não ocupam os cinco espaços colecionáveis.

Potencial crescente de impacto/utilidade; não tornar cartas iniciais obsoletas. Custos geralmente crescentes, exemplos I 1, II 1–2, III 2, IV 2–3, V 3–5; números ilustrativos. Preservar eficiência situacional das cartas baratas. Catálogo de nomes, efeitos, custos, alvos e duração pendente. Não confundir progressão de cartas com superioridade de classes. Filtrar ofertas impossíveis de pagar pela capacidade efetiva, considerando exceções legítimas de relíquias; saldo momentâneo não é filtro obrigatório.

Collection permanente separada da mão temporária. Lista lateral de 14 classes, progresso por classe e total, filtros classe/descoberta/custo/tipo, arte e molduras PNG oficiais. Desconhecidas ocultam arte, nome e efeito na galeria; NEW para novas. Acesso temporário em fase temática não desbloqueia permanentemente a carta. Taxonomia Offensive/Support e demais tipos a validar; Recruitment/Upgrade/Revive contextuais fora da coleção.

## 6. Card Pool dinâmico e heróis únicos

Hero Stage: protagonista tem acesso temporário às cinco cartas temáticas independentemente da coleção. Secundários entram por ofertas aleatórias de recrutamento, com escolha do jogador entre opções; somente cartas permanentemente conquistadas da classe entram no pool após recrutamento. Exemplo Archer protagonista (5), Mage secundário (2), Paladin secundário (1): oito cartas temáticas elegíveis, não oito cartas na mão. Boss Stage: protagonista escolhido livremente, somente cartas conquistadas para todas as classes. Relic Trials: regras específicas pendentes.

Máximo de três classes únicas recrutadas por partida, incluindo protagonista; começa com uma. Ao preencher as vagas, não oferecer novas classes. Vagas permanecem reservadas mesmo após morte; não substituir morto por outra classe. Necromancer único autorizado a invocar unidades auxiliares, que não ocupam vagas. Cartas contextuais independentes da coleção:

| Estado | Ação | Resultado |
|---|---|---|
| Nunca recrutado, vaga disponível | Recruit / Recrutar | Entra nível 1 |
| Vivo, nível 1–4 | Upgrade / Evoluir | +1 nível |
| Morto | Revive / Ressuscitar | Retorna no nível conquistado |
| Vivo, nível 5 | Não oferecer | Sem duplicata ou nível adicional |

Nível temporário 1–5 independente do Mastery Rank. Morte ocasional significativa, sem perda de nível; sem ressurreição automática base. Validar contexto novamente no uso, atomicamente com energia. Custos, HP de retorno, efeito de evolução sobre HP e destino de cartas já na mão quando inválidas pendentes. Suspender novas ofertas temáticas de mortos e manter cartas já na mão é proposta a validar.

Seleção com pesos por categoria e classe, não sorteio uniforme de todo catálogo: favorecer recrutamento no início, equilibrar evolução e cartas no desenvolvimento, favorecer ressurreição quando necessário, excluir upgrades máximos. Evitar azar impeditivo, composição completa cedo demais e diluição prejudicial. Garantias, pesos, intervalos e menos de três opções elegíveis pendentes. Progressão de potencial reduz, mas não elimina diluição; testar valor esperado e eficiência por energia.

## 7. Battle Preparation
Escolher fase, inspecionar desafio e confirmar entrada. Hero Stage mostra protagonista obrigatório e arsenal temporário; Boss Stage permite escolher um protagonista e mostra coleção permanente elegível. Não selecionar secundários antecipadamente. Mostrar inimigos predominantes, dificuldade, objetivo, recompensa, condições, capacidade de mão/energia e requisito permanente de chefe. Não revelar cronograma exato. Relíquias equipadas exclusivamente na tela Relics, três slots somente leitura na preparação. Validar snapshot de atributos e equipamento antes de iniciar. Não iniciar até confirmação.

## 8. Hero Mastery e Hero Souls
Todos os 14 heróis disponíveis, sem silhuetas de classes bloqueadas ou requisitos regionais. Tela Heroes: lista, sprite, atributos, rank, saldo de Souls da classe, melhorias e arsenal. Hero Souls exclusivamente por participação efetiva em vitória, pequena quantidade por classe participante; derrota/abandono não concede. Classe nunca recrutada não recebe. Quantidade, escala por dificuldade, repetição e elegibilidade de mortos antes da vitória pendentes. Não vincular ao território ou à classe protagonista. Registrar classes participantes distintas e conceder atomicamente por ID de partida; mostrar recompensas por classe no resultado.
### 8.1 Aprimoramentos permanentes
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
| I | Awakened | 0 | Basic Attack + Primary Skill |
| II | Adept | 3 | Libera Skill Recovery e Skill Power |
| III | Veteran | 8 | Marco intermediário |
| IV | Elite | 15 | Ultimate Skill |
| V | Ascended | 30 | Desenvolvimento completo |

Rank IV permite aproveitar a Ultimate durante a metade restante da progressão. Rank V não exige pagamento adicional. A interface mostra bônus atual/próximo, custo, níveis adquiridos, MP e marcos; feedback de evolução e revelação de habilidades previsto. Bloquear compras sem saldo, fora da sequência, acima do máximo ou antes do rank exigido. Mastery Rank é permanente e distinto do Hero Level 1–5 durante a partida.

### 8.2 Arsenal e Ultimate Skills
Basic Attack e Primary Skill autônomos desde Rank I; Ultimate Skill exclusiva desbloqueada no Rank IV. Três cadências independentes; Ultimate automática com cooldown próprio mais longo é a direção proposta, evitando microgerenciamento concorrente com cartas. Preservar recovery de movimento e restrição de invocações auxiliares ao Necromancer. A disponibilidade da Primary Skill desde Rank I é mudança futura de design, não comportamento atual do runtime.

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


## 9. Global Mastery
### 9.1 Global Mastery — separação obrigatória de responsabilidades

A Mastery Tree global é exclusivamente destinada a capacidades sistêmicas do jogador e ao desenvolvimento da torre. É proibido incluir melhorias permanentes de atributos, poder, ataques, habilidades, cooldowns ou desbloqueios de habilidades dos heróis nessa árvore, inclusive bônus coletivos aplicados diretamente a todos os heróis. Toda compra de melhoria permanente individual de herói pertence à tela Heroes (seção 8); Bestiary é exceção passiva coletiva (seção 12). Esta separação não elimina a progressão temporária durante a partida nem os efeitos de cartas sobre heróis.

Pilares aprovados da Global Mastery:

| Pilar | Responsabilidade |
|---|---|
| Hand Capacity | Aumentar o limite de cartas na mão, inicialmente 3. |
| Energy Capacity | Aumentar o limite de pontos de energia, inicialmente 3. |
| Energy Efficiency | Reduzir a quantidade de recurso de combate necessária para gerar um ponto de energia. |
| Tower Mastery | Única via de compra de aprimoramento permanente da torre. |

Outras melhorias globais relacionadas a cartas, energia e tempos sistêmicos (por exemplo, intervalo de Card Selection) podem ser avaliadas, desde que não aprimorem diretamente heróis ou suas habilidades. Categorias adicionais, níveis, custos, valores, evolução visual da torre e efeitos temporários de cartas sobre a torre permanecem sujeitos a definição. Não interpretar a exclusividade de aprimoramento permanente como autorização para remover efeitos temporários legados.

A árvore existente deverá ser revisada para respeitar essa separação na futura expansão. Preservar o runtime, os saves e os benefícios legados até autorização explícita de substituição e migração. Não transferir automaticamente níveis ou recursos entre sistemas.

### 9.2 Protótipo da nova Global Mastery

Direção aprovada: reconstruir a árvore conceitualmente, sem copiar a estrutura legada; intercalar melhorias de mão, energia, eficiência de Essence e torre em uma constelação conectada, evitando linhas exclusivamente dedicadas a um único atributo. O HTML demonstra rotas alternativas, conexões convergentes, estados bloqueado/disponível/adquirido, inspeção e compra simulada. Nenhuma conexão deve cruzar outra ou atravessar um nó. Topologia, regra de acesso por qualquer vizinho adquirido, custos, efeitos, limites finais e saldo de teste são propostas para avaliação visual e funcional, não especificações aprovadas. Essence é o recurso obtido dos inimigos para preencher a barra de energia, não uma moeda permanente de compra de masteries; moeda permanente ainda a definir.


## 10. Boss Encounters
### 10.1 Objetivo da campanha e requisitos de chefes — decisão aprovada

Derrotar todos os chefes do World Map constitui o objetivo principal do jogo. Cada chefe possui um requisito configurável de capacidade máxima de energia (minimum_max_energy). Um jogador com capacidade máxima 3 não pode enfrentar um chefe cujo requisito seja 5, mesmo que tenha concluído o caminho até ele. A capacidade máxima permanente é distinta do saldo de energia durante a partida; o requisito não representa pagamento de energia. A Global Mastery é a via de ampliação dessa capacidade. A condição energética é necessária, não substitui requisitos de acesso por conexões ou outros requisitos futuros aprovados.

Exibir requisito e estado de bloqueio na inspeção do chefe; validar antes de iniciar o confronto, não após a vitória. Registrar chefes derrotados de forma persistente por ID e derivar progresso do objetivo, sem duplicar contagem em repetições. Quantidade definitiva de chefes, valores individuais, recompensas e comportamento após derrotar todos permanecem pendentes. O HTML legado demonstra 28 chefes com requisitos ilustrativos derivados da distância ao centro e atualização conforme compras de Energy Capacity; não define balanceamento nem simula conclusão real de fases.

Validação futura: capacidade abaixo, igual e acima do requisito; saldo de energia não interfere no acesso; caminho bloqueado continua bloqueado mesmo com capacidade suficiente; persistência e contagem única de chefes; garantir rotas e recursos suficientes para alcançar todos os requisitos sem depender de recompensas inacessíveis.


Chefes são testes do repertório conquistado, com protagonista livre e somente cartas permanentes; recrutamento dinâmico e limite de três classes mantidos. Distribuir em patamares coerentes com progresso típico, sem presumir coleção completa. Cada chefe concede relíquia exclusiva na primeira vitória. Quantidade, mecânicas, requisitos individuais e encerramento da campanha pendentes.

## 11. Relics
### 11.1 Relics — personalização horizontal de gameplay

Direção aprovada para a expansão: relíquias modificam regras, condições e escolhas da partida, não são uma segunda árvore de atributos. Heroes desenvolve heróis; Global Mastery desenvolve capacidades permanentes e torre; Collection amplia ferramentas; Relics define estilos de jogo. Priorizar efeitos compreensíveis, especialização situacional e contrapartidas quando necessárias. Não prometer ausência de meta; testar diversidade de builds em fases distintas.

**Nomenclatura de interface (EN / PT-BR):** Card Selection / Seleção de Cartas; Next Selection / Próxima Seleção; Selection Interval / Intervalo de Seleção; Hand Capacity / Capacidade da Mão; Energy / Energia; Essence / Essência; Max Energy / Energia Máxima; Relics / Relíquias. CardDraft pode permanecer como identificador técnico interno. Preferir frases de benefício direto: “Choose from 4 cards instead of 3” / “Escolha entre 4 cartas em vez de 3”. Evitar jargão Draft na interface.

**Aquisição e equipamento:** todos os chefes concedem uma relíquia exclusiva garantida na primeira vitória. Relic Trials são nós especiais da constelação, com desafios temáticos e relíquias garantidas. Exemplos: Trial of the Empty Throne (mão reduzida), Trial of the Broken Crown (torre sem ataque), Trial of the Crimson Compass (hordas multidirecionais), Trial of the Abyss (geração energética reduzida), Trial of the Last Covenant (recursos iniciais limitados). Desbloqueio permanente, sem duplicatas, níveis, moeda própria ou hierarquia absoluta de raridade. Três espaços de equipamento, seleção antes da partida, sem troca durante o combate. Galeria com descobertas/desconhecidas, detalhes, origem e espaços equipados; presets futuros opcionais. Quantidade final e associação individual a chefes/fases pendentes: adequar os 24 conceitos ao número definitivo de chefes e Trials; não reutilizar recompensa exclusiva.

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
- Blood Pact: definir conversão vida/energia e limite seguro; não contornar capacidade máxima. Relentless Hourglass: calibrar cadência de hordas sem quebrar fase. Empty Throne: validar transição de mão vazia. The Last Covenant: revisar ação contextual de recrutamento/ressurreição conforme vagas reservadas e definir entrega quando mão cheia. Chaos Codex: diferenciar de Forbidden Grimoire; respeitar restrições da fase. Eternal Hourglass: exceção à pausa da seleção com mão cheia, no máximo uma oportunidade pendente; não exceder capacidade da mão.
- Nenhuma relíquia temporária satisfaz minimum_max_energy de chefe; validar acesso com capacidade permanente antes da partida.
- Arquitetura proposta: definições orientadas a dados, IDs estáveis, localização EN/PT-BR com fallback EN, inventário persistente e equipamento validado antes da partida; eventos centralizados CardPlayed, DraftGenerated, EnergySpent, EssenceGained, HeroRepositioned, HeroRecruited, TowerDamaged. Evitar polling por inimigo, cadeias recursivas, status negativos comuns e alocações desnecessárias. Preservar Lightweight Enemy System, E11/E08.1 e lógica compartilhada Hero Lab/partida.
- Testar combinações, limites, mão cheia, energia cheia, ativação única, restrições de fase, persistência isolada, ausência de ciclos infinitos e desempenho em alta densidade. Valores finais, ordem de resolução, arredondamento, efeitos ainda indefinidos e mapeamento de recompensas exigem especificação posterior. Nenhuma migração ou implementação de runtime autorizada.


## 12. Bestiary
### 12.1 Bestiary — Enemy Mastery (direção aprovada)

O Bestiary oferece progressão passiva permanente por tipo individual de inimigo, incentivando farm direcionado e exploração de fases com determinada composição de hordas. Não há famílias, relíquias de caça, moedas, compras, missões aceitas manualmente ou requisito de domínio para concluir a campanha. Chefes mantêm suas recompensas e objetivo próprios; não integram esta proposta de farm de inimigos comuns.

**Descoberta e domínio:** cada espécie tem ID estável, estado descoberto e contador acumulado de eliminações elegíveis. Descoberta na primeira eliminação; três níveis cumulativos, independentes por espécie. Referência inicial:

| Estado | EN | PT-BR | Eliminações |
|---|---|---|---:|
| Descoberta | Discovered | Descoberto | 1 |
| I | Studied | Estudado | 100 |
| II | Hunted | Caçado | 250 |
| III | Mastered | Dominado | 500 |

Limiares configuráveis por espécie, estritamente crescentes e proporcionais à frequência de aparição; criaturas raras devem exigir menos eliminações quando necessário. Rank III completa o domínio; contador pode continuar para estatística, sem novas recompensas. Eliminações anteriores não são consumidas ao subir de rank.

**Recompensas:** três bônus passivos permanentes, automáticos, cumulativos, únicos por espécie/rank, visíveis antes de conquistados após descoberta. Preferir um mesmo atributo nos três ranks, relacionado à identidade do inimigo. Aplicáveis em qualquer fase, não apenas contra a espécie dominada. Categorias Tower (vida, dano, velocidade, alcance), Cards (intervalo de seleção, área, dano, eficiência de Essência), Heroes (vida, ataque, velocidade, poder de habilidade). Exceção explícita às seções 8 e 9: Heroes continua única tela de compras de melhorias individuais; Global Mastery continua única árvore de compras de melhorias da torre e capacidades sistêmicas; Bestiary pode conceder pequenos bônus passivos coletivos de coleção a heróis, torre e cartas, sem compras ou desbloqueio de habilidades. Não adicionar upgrades de heróis à Global Mastery.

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


## 13. Economia e persistência
Essence/Energy temporárias; Hero Souls específicas por vitória; cartas permanentes acumuladas até o patamar da fase II–V vencida; relíquias únicas por chefes/Trials; Bestiary por eliminações inclusive derrota. Não há coleta de Ashes durante a batalha; eventual concessão de Ashes como recompensa de conclusão e uso na Global Mastery permanecem a confirmar, assim como recompensas recorrentes e destino de moedas, contratos, cristais, raridades e Soul Bar legados. Remoções conceituais não autorizam apagar funcionalidades ou migrar saves.

## 14. Arquitetura e validação
Modelos orientados a dados: StageDefinition (ID, vizinhos, tipo, classe protagonista, profundidade, pré-requisitos, cronograma de spawn, inimigos, objetivo, recompensas, minimum_max_energy); CardDefinition (ID, classe, ordem I–V, tipo, custo, alvo, efeito, localização); estado de run (energia, mão, timer, protagonista, classes recrutadas, estado vivo/morto e nível, participantes); perfil (conclusões, cartas, Souls, níveis de mastery, relíquias, contadores Bestiary). Derivar ranks, MP, revelação e elegibilidade; não duplicar estados. Resolver pool ao mudar composição/estado, validar novamente no uso. Compras e recompensas atômicas e idempotentes. Resolver central de atributos, cadências independentes, recovery 0,5 s, Hero Lab e arena compartilhados, E11/E08.1 e Lightweight Enemy System preservados. Localização EN/PT-BR fallback EN. Perfis isolados, sem saves reais. Meta 500 inimigos comuns simultâneos a 60 FPS sujeita a medição.

Gates futuros: validar grafo (70 fases, cinco por classe, recompensas acumuladas, gates de profundidade por chefes, acesso a todos chefes, sem cruzamentos); revelação e persistência; pool protagonista/secundário/chefe, cartas desconhecidas temporárias, recrutamento/limites/morte/nível, energia e drops inválidos; recompensas únicas e Souls por vitória; mastery e relíquias sem ciclos; combate com protagonistas de suporte e diferentes composições, pressão e desempenho. Testes direcionados até 30 s quando aplicável; não confundir compilação com validação.

## 15. Pendências e próximo gate
Topologia definitiva, quantidade/posição de chefes e Trials, objetivos e cronogramas de fases, catálogo das 70 cartas e 14 ultimates, custos/efeitos, pesos de seleção e garantias, economia e repetição, morte e descarte, valores de mastery e relíquias, onboarding, encerramento. Durações e Threat Budget são referências de design, não parâmetros finais. Não expandir escopo.

Próximo gate: fechar contratos mínimos de combate, cartas, economia e progressão para uma primeira fatia de runtime, mediante autorização explícita. Os protótipos web foram atualizados; não constituem validação de runtime. Master GDD, Plano Operacional e runtime somente em etapas autorizadas.

## 16. Protótipos web — atualização de 19/12/2026

- [Documentação interativa](index.html), commit `e304fd9`: Collection restaurada com molduras PNG, filtros e progresso; título Conquiste o arsenal de cada classe integrado à Collection; mão inferior central com hover de elevação de 22% no mockup; entradas somente pelo topo e laterais. Catálogo ilustrativo, não definitivo.
- [Guided Experience](../playable-experience/index.html), commit `a5ccbd8`: apresentação independente ocupando a janela do navegador, HTML/CSS/JS puro, sem engine, backend ou dependências externas. Doze estados pré-programados: constelação, preparação, invasão, seleção, recrutamento, reposicionamento, seleção ofensiva, aplicação, conclusão, vitória, desbloqueio e retorno ao mapa. Onboarding contextual, EN/PT-BR, reinício, assets oficiais e transições simples. Cartas sem rótulo redundante ENERGY/ENERGIA; custo numérico permanece. Archer II, recompensas, arsenal e mapa reduzido são exemplos, não parâmetros aprovados. A demonstração parte de progresso ilustrativo e não representa um perfil novo nem valida persistência, balanceamento ou combate. A interação por clique é simplificação demonstrativa; runtime mantém drag/drop conforme seção 4.
- Validação registrada: sintaxe JavaScript; inspeção visual e teste integral em navegador não comprovados. Nenhuma alteração no jogo Godot, Master GDD ou Plano Operacional.

## Diretriz permanente de prototipagem de interface

**UI estrutural de alta fidelidade, gráfica de baixa fidelidade:** planejar desde a primeira implementação a diagramação próxima da final, hierarquia, dimensões, navegação, seleção, foco de teclado, hover, clique, estados bloqueados/concluídos, feedback e retorno/cancelamento. Usar Containers, Theme e StyleBoxFlat compartilhados, geometria simples, cores sólidas, tipografia e transições leves; sem novas imagens, texturas, molduras ou ornamentação de interface. Preservar assets de gameplay e apresentações já aprovadas. Referência estrutural: screens.html e guided-experience.html V2. Validar em 1280×720, 1600×900 e janela mínima; não antecipar funcionalidades futuras nem substituir layout por listas de debug. O acabamento posterior deve trocar a camada visual sem reconstruir fluxos. Cada gate inclui revisão visual e interativa.

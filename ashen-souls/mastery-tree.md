# Ashen Souls — Global Mastery Tree 3.0

**12/12/2026 — Catálogo, custos, dependências, migração e regras gerais aprovados pelo desenvolvedor.** Baseline configurável de playtest; implementação e layout geométrico pendentes. [Master GDD 0.28](index.html) · [Hero Soul Mastery](hero-soul-mastery.md) · [Sanctuary UX/UI](sanctuary-ux-ui.md) · [Soul Contracts](soul-contracts.md) · [Relics](relic-system.md).

## 1. Princípios
Ashes exclusivamente para melhorias globais. Hero Souls exclusivamente para melhorias de classe em Heroes, após despertar; relíquias são coleção/loadout e moedas compram contratos. Sem conversão de recursos. Remover 56 nós individuais e seis upgrades de probabilidade de tier de pacotes; preservar progresso adquirido conforme migração. Não acrescentar ganho permanente de Ashes por inimigo, raridade individual ou conversão de contrato para tier superior.
Raiz gratuita e não comprável; seis regiões independentes, 42 melhorias compráveis. Cada cadeia começa na raiz ou em ramificação estrutural gratuita; apenas etapas anteriores da mesma cadeia são pré-requisitos. Sem compra de nó sem efeito. Não exigir outra região para iniciar uma cadeia.

| Região | Nós | Ashes |
|---|---:|---:|
| Economy | 15 | 5095 |
| Tower | 6 | 620 |
| Heroes | 8 | 610 |
| Tactics | 4 | 630 |
| Roguelike | 6 | 1000 |
| Relics | 3 | 1950 |
| Total | 42 | 9905 |

## 2. Economy
### Reserves (cadeia I–VII)
| Etapa | Aumento | Capacidade | Ashes |
|---|---:|---:|---:|
| 1 | +2 | 7 | 5 |
| 2 | +2 | 9 | 70 |
| 3 | +2 | 11 | 130 |
| 4 | +2 | 13 | 220 |
| 5 | +2 | 15 | 350 |
| 6 | +2 | 17 | 500 |
| 7 | +3 | 20 | 750 |

Inicial 5; máximo 20; total 2.025 Ashes. Preservar custo inicial de 5. Compra aumenta saldo disponível e capacidade pelo mesmo delta, preservando moedas já gastas; não renovar estoque ou restaurar integralmente por compra. Reposição normal no encerramento da run.

### Contracts (cadeia I–VIII)
| Etapa | Nova oferta | Common/Rare/Epic | Ashes |
|---|---|---|---:|
| 1 | +1 Rare | 2/1/0 | 40 |
| 2 | +1 Common | 3/1/0 | 80 |
| 3 | +1 Rare | 3/2/0 | 150 |
| 4 | +1 Epic | 3/2/1 | 250 |
| 5 | +1 Rare | 3/3/1 | 350 |
| 6 | +1 Common | 4/3/1 | 500 |
| 7 | +1 Rare | 4/4/1 | 700 |
| 8 | +1 Epic | 4/4/2 | 1000 |

Inicial 2/0/0; máximo 4/4/2. Total 3.070 Ashes. Cada oferta é uma compra possível, não contrato gratuito; novas ofertas disponibilizadas sem renovar as consumidas. Contratos custam 3/5/7, geram exatamente 1 herói T1/T2/T3 respectivamente. Estoque completo custaria 46 moedas, capacidade 20, logo exige escolha. Cartas não dependem dos desbloqueios da loja. Reserves e Contracts independentes.

## 3. Tower
Três cadeias independentes I → II; valores lineares.
| Melhoria | Efeito por aquisição | Ashes |
|---|---|---:|
| Tower Vitality I | +15% HP máximo | 30 |
| Tower Vitality II | +15% HP máximo | 150 |
| Tower Strength I | +10% ATK | 40 |
| Tower Strength II | +10% ATK | 180 |
| Tower Tempo I | +10% frequência de ataque | 40 |
| Tower Tempo II | +10% frequência de ataque | 180 |
Total 620. Máximos +30% HP, +20% ATK, +20% frequência. Sem regeneração permanente nesta versão. Auditar valores legados e evitar enfraquecimento silencioso de aquisições existentes.

## 4. Heroes (globais)
Oito melhorias de etapa única e independentes, não exigem despertar, afetam todas as classes presentes/futuras.
| Melhoria | Efeito | Ashes |
|---|---|---:|
| Greater Vitality | +1 HP máximo | 40 |
| Greater Strength | +1 ATK | 60 |
| Greater Agility | +1 ponto MOVE SPD | 45 |
| Greater Reach | +1 ponto ATK REACH | 45 |
| Swift Projectiles | +1 ponto PROJECTILE SPD | 50 |
| Combat Mastery | +10% frequência do ataque básico | 100 |
| Arcane Knowledge | +5 p.p. Skill CDR | 150 |
| Soul Wisdom | +15% XP coletiva | 120 |
Total 610. Pontos MOVE SPD/ATK REACH/PROJECTILE SPD usam conversão vigente auditada, não unidades diretas de mundo. Projéteis apenas quando aplicável; não alterar velocidade de animação. ATK básico e skill respeitam seus coeficientes. +1 HP/ATK são pontos diretos.

## 5. Tactics
| Etapa Tactical Command | Redução | Cooldown de referência | Ashes |
|---|---|---|---:|
| 1 | −0,3 s | 4,7 s | 50 |
| 2 | −0,3 s | 4,4 s | 100 |
| 3 | −0,3 s | 4,1 s | 180 |
| 4 | −0,3 s | 3,8 s | 300 |
Total 630. Cadeia I–IV; 5 s base, 3,8 s final. Forgotten Hourglass aplica −20% sobre cooldown após reduções fixas: 3,04 s com cadeia completa. Não modificar recuperação autônoma, ataque básico ou cooldown de skill. Mínimo global de 2 s.

## 6. Roguelike
| Melhoria | Efeito por aquisição | Ashes |
|---|---|---:|
| Soul Attunement I | −5% capacidade Soul Bar | 100 |
| Soul Attunement II | −5% capacidade Soul Bar | 240 |
| Spell Power I | +10% dano de cartas Active Offensive | 100 |
| Spell Power II | +10% dano de cartas Active Offensive | 240 |
| Blessed Recovery | +10% cura produzida por cartas Active Support | 140 |
| Expanded Magic | +10% raio de cartas ativas com área | 180 |
Total 1.000. Soul Attunement e Spell Power são cadeias I → II; Blessed Recovery e Expanded Magic independentes. Redução da Soul Bar modifica cada limiar base, preserva excedente e saldo permanente; não exibir números. Cura de cartas de suporte inclui Tower Restoration (convenção de escopo do efeito aprovado), não cura de skill de herói ou level up. O bônus de raio vale para cartas ativas com área e escala os dois semieixos usados na seleção automática, nos acertos e nos VFX. Sempre três cartas, uma escolha, sem reroll, sem estoque de ativas.

## 7. Relics
| Slot desbloqueado | Ashes |
|---|---:|
| 1 | Gratuito |
| 2 | 250 |
| 3 | 600 |
| 4 | 1100 |
Cadeia 2 → 3 → 4 independente das demais regiões. Total 1.950. Não aumentar chances de descoberta. Equipamento apenas no Santuário; snapshot pré-run.

## 8. Resolver centralizado de atributos
Ordem geral aprovada: (1) referência da classe/tier/torre; (2) bônus fixos; (3) soma de percentuais do mesmo atributo de todas as fontes elegíveis; (4) coeficientes e modificadores específicos por escopo (básico, skill, carta, alvo chefe, cura produzida/recebida); (5) clamps e resolução. Aplicar cada ID uma única vez, preservar efeitos de classe legados e precisão fracionária. Bônus condicionais são avaliados quando o estado muda, sem acumular a cada frame. Não multiplicar percentuais do mesmo atributo independentemente.
Ex.: Knight ATK base 2 +1 global, nível 5 +40%, 3 Warrior's Might +30%, Soul of the Ancients +15%: (2+1)×(1+0,85)=5,55. Meteor Shower com Spell Power I/II e Ancient Grimoire: 5×1,45=7,25; Expanded Magic + Astral Prism: 100×1,30=130 px. Cura produzida/recebida são escopos distintos; limitar HP ao máximo. XP coletiva preservada, inclusive fracionária; Soul Wisdom +15%, Soulbound Ring +25%, Soul Growth +20% por stack somam no mesmo atributo. Ashen Lantern e Soul Attunement somam reduções do limiar base; não alteram ganho de Ashes.
Frequência adicional e redução direta do intervalo são grandezas distintas: proposta operacional coerente com exemplos aprovados: intervalo básico efetivo = intervalo de referência × (1−redução direta) / (1+soma dos bônus de frequência), limitado ao mínimo. O bônus de nível reduz diretamente o intervalo, não deve ser contado também em ATK SPD. Skill CDR é soma de pontos percentuais, aplicada exclusivamente ao cooldown da skill; respeitar limites legados de contribuição individual (auditar) e o teto combinado. Reposicionamento aplica reduções em segundos antes de percentuais. Coeficientes de skill alteram seu valor explícito, não reaplicar ATK global. Dano recebido usa redução total limitada, uma vez por hit. Dano contra chefe é modificador de alvo, não alteração de atributos do inimigo. Não criar status negativos nos comuns. [Bestiary 1.0](bestiary-system.md) é fonte adicional de modificadores permanentes gratuitos, ativados na próxima run: cinco espécies por família de bônus, total isolado +10% HP/ATK/frequência/alcance da torre, +10 p.p. redução de dano da torre e +5% HP global dos heróis. Somar aos percentuais do mesmo atributo, respeitar caps; não contar como compras da árvore.

| Limite global inicial | Valor |
|---|---:|
| Skill CDR combinado | 50% |
| Redução de dano recebido | 60% |
| Redução de capacidade Soul Bar | 30% |
| Cooldown mínimo de reposicionamento | 2 s |
| Intervalo mínimo de ataque básico | 0,20 s |

Parâmetros configuráveis; auditar conflitos com caps e conversões atuais antes de implementação. Os exemplos de composição esclarecem a regra; escopos e exceções legados exigem testes focais. Não alterar recuperação de movimento de 0,5 s, lógica de ataque/skill, atributos fixos de inimigos, nem reintroduzir sistemas de status.

### 8.1. Transição do resolver — decisão aprovada na P02.1 (12/12/2026)

A composição aditiva descrita acima é o contrato de design para novas fontes elegíveis do mesmo atributo e escopo, não uma autorização para mudar o balanceamento legado durante a P02. A [auditoria P02.1](relatorios/p02-1-auditoria-atributos-baseline-equivalencia.md), suas [fichas e medidas](relatorios/p02-1-fichas-maestrias-medidas.md) e o [baseline congelado](relatorios/p02-1-baseline-equivalencia.json) são referências de equivalência obrigatórias.

- Um único núcleo tipado, sem dependência de cenas, recebe referências imutáveis e operações explícitas por ID de fonte, atributo, escopo e estágio. O adaptador legado preserva a ordem e os fatores atuais de classe, globais, maestrias e buffs; não há segundo runtime de combate nem opção de regra para o jogador. P02.2 implementa e compara isoladamente; P02.3 integra os consumidores da run e do Hero Lab após aceite.
- Preservar as 14 classes, as variantes de raridade até a substituição autorizada na P04, os 89 IDs legados e os efeitos das 56 maestrias individuais (incluindo as sete revisões E10). Exemplos de equivalência: Assassin 1,5/1,10² = 1,239669 s; com Anthem +25%, intervalo nominal estacionário de 0,991736 s (relógio acelerado no legado); Lancer MOVE 99 px/s; Archer projétil 422,4 px/s; Mage ATK 5,06 no cenário auditado. Não substituir por 1,25 s, 1,034483 s, 97,5 px/s, 416 px/s ou 5,00 sem decisão explícita de balanceamento.
- O contrato aditivo futuro deve ser exercitado com entradas sintéticas, sem habilitar níveis, cartas, relíquias, passivas ou novas maestrias. A normalização das fontes legadas e a composição entre fontes antigas e novas precisam de decisão explícita antes da integração dos sistemas futuros; não inventar uma fórmula híbrida de produção nem manter exceções sem plano de revisão.
- Caps atuais preservados: Skill CDR combinado de 25% no checkout; redução experimental de stagger limitada a 25%, sem cap genérico equivalente de dano; piso de drag de 0,1 s; sem piso global de 0,20 s para o básico; Soul Bar inexistente. Os limites da tabela anterior são configuráveis e testáveis em isolamento, sem ativação antecipada. Recovery de 0,5 s permanece independente.
- Distinguir frequência, redução direta de intervalo, segundos fixos, Skill CDR, alcance de ataque/lançamento, raio, largura e detecção. Preservar precisão fracionária dos atributos contínuos, tipos discretos legados e separação entre simulação e apresentação. Não alterar regras de arredondamento, HP residual ou dados existentes por conveniência.
- Preservar precedência, renovação e expiração de buffs, regras de cura/escudo, carga proporcional da skill ao alterar CDR, snapshots de projéteis, áreas e invocações, timing de captura, coeficientes específicos aplicados uma vez e exceção existente do chefe em Nature's Grasp. O resolver não executa combate nem gerencia relógios, HP corrente ou status ativos.
- Resolver a partir das referências sem mutar catálogos nem acumular modificadores ao repetir a operação; recalcular no spawn ou mudança relevante de fonte/contexto, não por frame. Usar identidade e escopo para impedir aplicações duplicadas, sem confundir stacks legítimos de fontes futuras com duplicatas. Não rotear compras econômicas pelo resolver de atributos.
- Nenhuma mudança de gameplay, dados de produção, migração ou save v4 ativo nesta entrega. Validação comparativa e funcional da integração na P02.3; alterações de balanceamento exigem autorização própria.

## 9. Topologia, interface e compras
42 compras lógicas, não obrigatoriamente 42 ícones independentes na tela: uma cadeia pode ser representada por nós visuais multinível com progresso e próximo custo, desde que cada etapa seja independente na persistência e cumpra dependência. A representação agrupada é uma opção visual coerente com os wireframes, não decisão final de quantidade de ícones. Seis setores, raiz gratuita, sem arestas cruzadas nem atravessando nós. Validar geometria completa inclusive oculta, posição estável, pan/zoom ancorado no cursor e foco. Nós ainda não revelados ficam ocultos; se houver indicador de bloqueio no wireframe, não revelar detalhes de nó oculto. Revelados permanecem visíveis com saldo insuficiente. Seleção abre painel lateral com nome, nível, efeito, estado, requisito e custo; compra explícita por confirmação, não clique/drag no canvas. Estados adquiridos/disponível/sem saldo/pré-requisito (quando revelado) distinguíveis sem depender apenas de cor. Ver [Sanctuary UX/UI](sanctuary-ux-ui.md). Topologia geométrica e layout final ainda não validados.

## 10. Migração e aceite
Auditar catálogo real (documentação antiga 33/35 nós, 56 individuais), IDs, saves, efeitos, custos, saldos e contratos reservados. Reutilizar IDs compatíveis; mapeamento versionado e idempotente. Preservar compras e benefícios legados, sem cobrança/efeito duplicado; se houver conflito material de valor ou progresso, reportar antes de alterar. Refund em Ashes pelo valor originalmente pago de upgrades de chance incompatíveis, após auditoria e mapeamento de valores realmente pagos; não inventar montante. Migração de classe preserva aquisições e efeitos mesmo sem despertar; novas compras exigem despertar. Não marcar classe desperta artificialmente nem cobrar novamente em Hero Souls. Validar pré-requisitos legados, casos inconsistentes e recuperação de save antes de migração real. Não resetar save.
Validar 42 compras e 9.905 Ashes; cada efeito real no jogo e Hero Lab, saldo/estoque, requisitos, efeitos fracionários, caps, layout e compras atômicas, sem resets/duplicações, sem alteração de saves no Lab. Medir Ashes por run e progressão (ex.: 150/run → 67 runs para custo total, hipótese, não meta de playtest). Implementação, coordenadas finais, parâmetros legados, limites de equipe, política de abandono/crash e balanceamento continuam pendentes.


## Referência de produção visual
[Permanent Progression — Visual Assets 1.0](permanent-progression-visual-assets.md): inventário dos assets recebidos e orientações de reutilização. Produção gráfica concluída; integração pendente. Não altera as regras deste documento.


### 10.1. Decisões de migração aprovadas — P09.1 (13/12/2026)

O desenvolvedor aprovou a conversão do saldo PM para Ashes em proporção 1:1, a preservação dos benefícios superiores adquiridos de HP/ATK da torre por compatibilidade sem duplicação (novas etapas continuam efetivas), a compensação fixa de 10/20 Ashes por ID de chance adquirido conforme preços históricos confirmados (máximo 90, recibo idempotente; não equivale a reembolso comprovado individualmente) e a preservação dos direitos das reservas antigas pagas, incluindo RNG, ordem e bônus de chance, com tier fixo exclusivamente para novos Soul Contracts. Conforme resumo do Codex, as quatro decisões foram consolidadas no mapa local docs/p09-1-mapa-migracao.json e quatro dos nove casos antes bloqueados passaram em memória. Rejeições por evidência insuficiente de variante, versão incompatível, ID desconhecido, aquisição duplicada e saldo incompatível continuam bloqueadas, sem migração forçada ou reset. Aceite definitivo da P09.1 pendente; valores exatos de compatibilidade e mapeamento por ID dependem do artefato técnico local. Nenhuma autorização para migração real, compras novas ou alteração de runtime.


### P09.1 — Aceite definitivo e escopo P09.2 (13/12/2026)

O desenvolvedor aprovou expressamente o mapa consolidado da P09.1 e as decisões de §10.1. As cinco rejeições esperadas permanecem protegidas. P09.2 autorizada somente no diagnóstico isolado: 39 compras efetivas (7.955 Ashes), três slots de relíquia indisponíveis até P11 (catálogo final 42/9.905). Aplicar contrato aditivo §8 às fontes novas elegíveis, utilizando o núcleo P02 e integração P07.2; preservar direitos adquiridos conforme mapa local, incluindo 56 efeitos individuais e compatibilidade da torre. Confrontar apenas casos afetados com baseline P02.1, não normalizar divergências materiais não cobertas pelo design/mapa sem decisão explícita. Não substituir ou regravar baseline legado. Compras atômicas, efeitos reais, paridade Lab/run. Interface final/topologia P09.4. Sem ativação de migração, conversão/restituição real, 14 novas individuais, relíquias ou Bestiary. Critérios operacionais detalhados no [Plano Operacional](operational-development-plan.md). Aceite do mapa não é autorização de migração real.


### P09.2 — Aceite da composição matemática (13/12/2026)

O desenvolvedor aprovou P09.2 e a preservação dos resultados matemáticos legados documentados em §8.1 (Assassin intervalo 1,239669 s; com Anthem 0,991736 s; Lancer MOVE 99; Archer projétil 422,4; Mage ATK 5,06 nos cenários auditados), mantendo composição aditiva para novas fontes elegíveis conforme §8 e limites aprovados. Preservar compatibilidade centralizada por fonte, escopo e estágio no resolver compartilhado, sem exceções hardcoded por classe ou regravação da baseline. Normalização futura que altere direitos/balanceamento exige autorização específica. 39/39 compras globais funcionais, 56/56 efeitos individuais equivalentes e três slots reservados P11 conforme resumo do Codex; aceite restrito ao playtest isolado. P09.3 autorizada conforme Plano Operacional. Nenhuma migração real autorizada.


### P09.4 — Validação integrada (13/12/2026)

Conforme resumo do Codex, a Mastery Tree do playtest isolado contém 42 compras em cadeias, seis regiões e três slots reservados P11. Topologia integral: 25 conexões, zero cruzamentos e zero travessias de nós. Interface e confirmação EN/PT-BR verificadas em 1280×720 e 1600×900. Ensaio de migração em cópias descartáveis (tests/metaprogression.gd) relatado como aprovado quanto a preservação da origem, direitos, reservas e RNG, compensação única, falha de gravação, backup, recarga, idempotência e cinco rejeições do mapa. P09.4 e P09 aguardam aceite explícito. Migração real continua bloqueada, mesmo após aceite, até autorização específica.


### P09 — Aceite integral (13/12/2026)

P09.4 e P09 aprovadas expressamente pelo desenvolvedor conforme resumos de validação no ambiente isolado. Catálogo global/individual, compatibilidade matemática, interface, topologia e ensaio integrado em cópias descartáveis aceitos. As três compras de slots de relíquias permanecem reservadas até P11. Migração real, ativação em produção e restituição efetiva continuam bloqueadas até autorização explícita independente.


### P11.3 — Autorização dos slots de relíquias (13/12/2026)

P11.2 aceita tecnicamente, P11.3 autorizada no playtest isolado para habilitar as três compras reservadas existentes (§7), em cadeia 250/600/1.100 Ashes, capacidade inicial 1 e máxima 4, total global 42 compras/9.905 Ashes após validação. Preservar IDs, custos, topologia P09.4, compras anteriores, atomicidade e geometria sem cruzamentos/travessias. Nenhum efeito sobre chance de descoberta; não conceder relíquias automaticamente. A autorização não comprova implementação e não permite migração real.


### P11.3 — Validação dos slots (13/12/2026)

Conforme resumo do Codex, as três compras reservadas de capacidade de relíquias foram habilitadas em cadeia no perfil isolado, completando 42 melhorias globais e custo agregado de 9.905 Ashes. Compra confirmada, rollback, recarga e efeito na jornada seguinte relatados como validados. A geometria integral aprovada na P09.4 permanece requisito; o resumo P11.3 não apresenta nova medição nem confirmação explícita de invariância. Aguarda aceite explícito P11.3/P11. Sem migração real.


### P11 — Aceite funcional e sequência P12 (13/12/2026)

P11.3/P11 aceitas funcionalmente pelo desenvolvedor; três compras de capacidade habilitadas, 42 globais/9.905 Ashes conforme resumo. Geometria P09.4 permanece requisito, invariância após slots não explicitada. P12 autorizada somente no perfil isolado para passivas gratuitas do Bestiary conforme [Bestiary §7](bestiary-system.md), fontes únicas por espécie, snapshot pré-run, composição aditiva elegível e caps; não contam como compras da árvore nem alteram custo. Sem migração real.

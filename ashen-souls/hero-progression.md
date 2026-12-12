# Ashen Souls — Hero Leveling, Soul Awakening & Soul Mastery 1.1

**12/12/2026 — Estrutura aprovada pelo desenvolvedor; implementação e playtest pendentes.** Complementa [Master GDD 0.26](index.html). Hero Souls (Almas de Herói) é o recurso universal das melhorias individuais, distinto de Ashes e do estado Soul Awakening. [Catálogo anterior de 56 maestrias](hero-masteries.md) é baseline para revisão, não especificação da nova topologia.

## 1. Evolução durante a run
Todos os heróis reencarnam no nível 1, com atributos de classe/tier e melhorias permanentes já adquiridas. Nível máximo inicial: 5. XP e nível são temporários, mantidos por instância, inclusive duplicatas da mesma classe. Não reiniciar nível/XP ao mudar profundidade. Herói recém-recrutado começa nível 1, XP 0, sem receber XP de mortes anteriores. Não conceder níveis iniciais automáticos por profundidade, tier ou estado de despertar.

## 2. Experiência integralmente coletiva
| Acontecimento | XP por herói vivo elegível |
|---|---:|
| Inimigo comum derrotado (qualquer fonte de dano) | +1 |
| Chefe derrotado | +10 |

- Cada morte lógica de inimigo comum concede exatamente 1 XP a cada herói vivo em campo, independentemente de distância, participação, golpe final ou fonte: ataque básico, skill, torre, carta ativa ou invocação. Não dividir XP pelo número de heróis. Não conceder XP extra por golpe final, participação, invocação ou seu proprietário. A morte do chefe utiliza o crédito próprio de 10 XP, não soma o crédito comum. Valores configuráveis para playtest.
- Invocações não são heróis recrutados e não recebem nível ou despertar por este sistema. Uma eliminação causada por invocação concede a mesma XP coletiva de qualquer outra; seu invocador vivo recebe somente a mesma XP dos demais.
- Inimigos comuns gerados por eventos e Treasure Goblin derrotado concedem 1 XP coletiva base normal (modificadores vigentes); objetivos de altar/baú/portal e fuga do goblin não geram XP adicional. Ver [World Events 1.0](world-events.md). Heróis mortos, ainda não reencarnados ou fora da run não recebem XP. Nenhuma recompensa retroativa. Processar cada morte uma única vez, independentemente de hits simultâneos ou duração de efeitos visuais. Não usar coleta de Ashes como gatilho de XP. Recompensas de baú não concedem XP adicional; heróis recrutados pelo baú não recebem retroativamente XP daquele chefe.
- Conceder XP de chefe no evento de morte lógica, antes da entrega do baú e encerramento válido da run, respeitando a precedência de derrota simultânea. Herói precisa estar vivo no momento de receber XP; não ressuscitar por level up. Eventos de morte/encerramento simultâneos exigem ordem determinística e teste.
- A carta passiva Soul Growth concede +20% de XP por aquisição, até 3, uniformemente aos heróis vivos elegíveis; manter XP fracionária/acumulador equivalente, sem arredondar para zero o bônus por morte. Soulbound Ring equipada concede +25% XP coletiva, compatível com Soul Growth, composição a validar; não reintroduzir crédito individual. Ver [Roguelike Cards 1.2](roguelike-cards.md). A distribuição pode ser processada pelo evento coletivo de morte, sem rastrear histórico de dano, cura, buffs ou objetos de XP. Classes de suporte evoluem pelas mesmas regras.

## 3. Curva de experiência
| Evolução | XP adicional | XP acumulada |
|---|---:|---:|
| 1 → 2 | 15 | 15 |
| 2 → 3 | 25 | 40 |
| 3 → 4 | 35 | 75 |
| 4 → 5 | 45 | 120 |

Valores iniciais aprovados para testes; excedente preservado até nível 5, sem progresso acima do máximo. Resolver todos os limiares atravessados por um crédito, sem duplicar bônus. Um herói sem XP de chefes precisa estar vivo durante 120 mortes de comuns para chegar ao nível 5. Ajustar curva com densidade das hordas após playtest, sem criar tratamento por classe. Possível ganho global de XP pela Mastery Tree é ideia futura, não requisito desta etapa.

## 4. Bônus temporários por nível
| Atributo | Por evolução | Total no nível 5 |
|---|---:|---:|
| HP máximo | +10% | +40% |
| ATK | +10% | +40% |
| MOVE SPD | +5% | +20% |
| Intervalo do ataque básico | −5% (baseline provisório) | −20% |
| ATK REACH | — | — |
| Skill CDR | — | — |

O desenvolvedor aprovou a inclusão da redução do intervalo básico, sem definir percentual; adota-se −5 pontos percentuais por evolução como referência provisória configurável para playtest, não valor final aprovado. Crescimento linear sobre referência sem bônus de nível, não composto: multiplicadores de HP/ATK = 1 + 0,10 × (nível−1); MOVE SPD = 1 + 0,05 × (nível−1); intervalo básico = 1 − 0,05 × (nível−1). Exemplo: intervalo de referência 1 s → 0,95/0,90/0,85/0,80 s, equivalente a +25% de frequência no nível 5 isoladamente. Aplicar o modificador de nível uma única vez no resolver de cadência existente (não também como bônus duplicado de ATK SPD); respeitar limites válidos de intervalo. Não reduzir cooldown de skill, recovery, duração de animação ou cooldown de reposicionamento por esta regra. Ordem exata de composição com maestrias, relíquias e cartas deverá ser definida no resolver de atributos antes da implementação; não alterar fórmulas legadas sem validação. Manter precisão fracionária de HP/ATK. Ao evoluir, recalcular HP máximo e restaurar HP atual integralmente ao novo máximo, sem invencibilidade, ressurreição ou reset de cooldown.

## 5. HUD e feedback
Preservar barra de HP e barra de carga da skill; pequeno indicador de nível, XP detalhada em tooltip/ficha contextual, sem terceira barra permanente sobre cada herói. Level up com feedback visual/sonoro breve e sem pausa. Nível 5 recebe aura espiritual enquanto a instância estiver viva, independentemente do estado permanente da alma; reutilizar sprite/efeito simples, sem luz dinâmica individual ou partículas pesadas. Remover aura ao encerrar instância/run. Não confundir aura de nível 5 com tier da classe.

## 6. Soul Awakening
Ao atingir nível 5 pela primeira vez, despertar permanentemente a alma da classe (não raridade ou instância): Slumbering Soul (Alma Adormecida) → Awakened Soul (Alma Desperta). Despertar uma vez por classe, idempotente mesmo com duplicatas atingindo nível máximo simultaneamente. Não exigir sobreviver até o fim: morte posterior e derrota normal não invalidam despertar; detalhes de abandono/crash a especificar. Heróis despertos continuam começando nível 1 e só ganham aura ao chegar novamente a 5. Despertar não concede Hero Souls automaticamente. Notificação Soul Awakened com classe e acesso às melhorias desbloqueadas, sem pausar combate; registro nos resultados e indicador de novidade em Heroes.

## 7. Heroes e melhorias
Mastery Tree contém apenas melhorias globais, nunca nós específicos de classe. Heroes mostra galeria, atributos, habilidades, estado da alma e ficha; ao selecionar alma desperta, exibir 5–10 melhorias possíveis, com custo em Hero Souls, descrição, efeito, pré-requisitos e aquisição. Alma adormecida não compra. Famílias: Attribute Mastery (atributos), Skill Mastery (ataque básico ou habilidade especial) e Class Mastery (passivas/especializações). Diferenciar melhorias por classe; exemplos anteriores do Knight são apenas conceitos, não catálogo aprovado. Aquisição permanente, aplicada desde reencarnação, sem repetir compras ou exigir novo despertar. Preservar progressão sequencial se compatível; dependências e custos serão definidos em novo catálogo.
As 56 melhorias existentes (4 por classe, sete revisadas na E10) são ponto de partida a aproveitar, revisar e ampliar para 5–10 por classe. Preservar IDs/efeitos adquiridos ou mapeamento explícito, sem apagar progresso, cobrar duas vezes ou aplicar efeito em duplicidade. Definir política de melhorias legadas compradas sem despertar antes da migração; não exigir pagamento retroativo. Não reintroduzir status negativos dos comuns.
Camadas independentes: tier fixo, nível individual da run, cartas temporárias, relíquias equipadas pré-run, Mastery Tree global permanente, Hero Soul Mastery permanente. Centralizar atributos efetivos, evitar multiplicadores duplicados e preservar ATK SPD/Skill CDR independentes.

## Integração com relíquias
Ver [Relic System 1.0](relic-system.md): heróis atuais e futuros recebem efeitos do loadout pré-run. Black Iron Idol e Soul of the Ancients dependem do nível atual 5. Heart of the Phoenix intercepta a primeira morte antes da morte lógica, mantém XP/nível e restaura 30% do máximo; não é ressurreição nem invencibilidade, carga única global por run. Ashen Chalice não amplifica cura integral de level up. Runic Talisman atua exclusivamente em Skill CDR. Centralizar modificadores e respeitar limites globais; validar composição antes de implementar.

## 8. Aceite futuro
Testar XP coletiva igual para todos os vivos (incluindo suporte), qualquer fonte de morte, invocações, torre, cartas, sem bônus individual ou divisão, sem XP a mortos/recém-recrutados retroativamente; 10 XP por chefe sem duplicação. Validar limiares/excedente, HP/dano/movimento e intervalo real dos básicos, skill cooldown inalterado, cura integral sem invencibilidade/reset, nível 5/aura, despertar único por classe, persistência em derrota e morte posterior, HUD e ausência de pausa. Validar compras com Hero Souls, efeitos reais, remoção de nós individuais da árvore e saves migrados. Hero Lab compartilha resolvers, permite experimentar níveis e efeitos, mas não concede progresso real, recursos, recordes ou despertares permanentes. Não marcar implementação como aprovada por compilação.

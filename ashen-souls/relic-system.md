# Ashen Souls — Relic System 1.0 · Collection & Loadout

**12/12/2026 — Catálogo de 20 relíquias, regras de descoberta e equipamento aprovados pelo desenvolvedor.** Valores configuráveis para playtest; implementação e validação pendentes. Complementa [Master GDD 0.27](index.html), [Boss System](boss-system.md), [Roguelike Cards](roguelike-cards.md) e [Hero Progression](hero-progression.md).

## 1. Princípio e equipamento
Relíquias são coleção permanente e especialização estratégica pré-run, distinta de melhorias cumulativas da Mastery Tree, Hero Soul Mastery e cartas temporárias. Começar com 1 slot desbloqueado e nenhum item descoberto; até 4 slots por três desbloqueios da Mastery Tree global (cadeia independente: slot 2 por 250, slot 3 por 600, slot 4 por 1.100 Ashes, total 1.950; [Mastery Tree 3.0](mastery-tree.md)). Não vender, consumir ou aprimorar relíquias individualmente nesta versão. Sem raridade, bônus de conjunto ou item exclusivo de chefe específico. Cinco especialidades editoriais, não restrições de equipamento. Slots vazios permitidos; equipar somente itens descobertos, um exemplar de cada ID, respeitando slots desbloqueados. Equipar/remover no Santuário antes da preparação; snapshot do loadout ao iniciar preparação da run, efeitos já válidos na reencarnação. Nenhuma troca ou autoequipamento durante a run. Itens e loadout persistem; efeitos/uso de ativação única reiniciam por run.

## 2. Descoberta e proteção contra azar
Exclusivamente no baú de chefe de duas caveiras (Greater Boss, Depth III regular: Zyrax, Dolmorr, Nethrion). Não conceder em outros chefes, Demon Lord, eventos, cartas, loja ou Hero Lab. Preservar Rare Contract, 10 Ashes e 10 Hero Souls garantidos do Greater Boss.

- Enquanto houver relíquias não descobertas, primeira derrota elegível de Greater Boss garante 1 descoberta. Demais baús elegíveis têm 40% de chance base de 1 relíquia; máximo 1 por baú. Depois de dois baús elegíveis consecutivos sem relíquia, o próximo garante descoberta (contador interno persistente por perfil, não exibido). Sucesso reinicia contador; falha incrementa. Não contar derrota da run antes do chefe, chefe de outra categoria, baú cancelado/duplicado ou testes do laboratório.
- Sortear apenas IDs ainda não descobertos do catálogo, inicialmente com pesos iguais (convenção de implementação a validar); não vincular pool ao chefe específico. Coleção completa: suprimir slot de relíquia, sem duplicatas, conversão em moeda, reroll ou recompensa substituta. Outras recompensas permanecem normais.
- Resolver resultado do baú uma única vez; apresentar descoberta no próprio modal de recompensa e registrar item e contador na confirmação, atomicamente/idempotentemente. Não rerrolar ao reabrir interface, clicar novamente ou recuperar o mesmo baú. Persistir descoberta após derrota normal posterior. Política de abandono/crash e recuperação de recompensa pendente deve ser fechada antes de implementação; não prometer comportamento de recuperação ainda não validado.
- Relíquia nova fica disponível para equipar no Santuário na próxima run; não aplica efeito à run atual.

## 3. Catálogo inicial
20 IDs distintos (IDs sugeridos para dados estáveis), 5 especialidades de 4 itens. Valores iniciais aprovados para testes, não balanceamento final.

### War — Guerra
| ID | Nome | PT-BR | Efeito |
|---|---|---|---|
| demon_hunters_sigil | Demon Hunter's Sigil | Sigilo do Caçador de Demônios | +20% dano causado por heróis contra chefes. |
| blade_of_the_fallen | Blade of the Fallen | Lâmina dos Caídos | +20% dano de ataques básicos de heróis melee. |
| eye_of_the_hunt | Eye of the Hunt | Olho da Caçada | +15% frequência e +15% alcance de ataques básicos de heróis ranged. |
| bloodstained_banner | Bloodstained Banner | Estandarte Ensanguentado | +35% ATK enquanto o herói vivo estiver abaixo de 40% do HP máximo. |

### Protection — Proteção
| ID | Nome | PT-BR | Efeito |
|---|---|---|---|
| ashen_chalice | Ashen Chalice | Cálice das Cinzas | +25% cura recebida pelos heróis, exceto restauração integral por level up. |
| heart_of_the_phoenix | Heart of the Phoenix | Coração da Fênix | Intercepta a primeira morte de um herói da run e restaura 30% do HP máximo; uma ativação global por partida. |
| black_iron_idol | Black Iron Idol | Ídolo de Ferro Negro | 15% de redução de dano recebido por heróis no nível 5. |
| forgotten_hourglass | Forgotten Hourglass | Ampulheta Esquecida | Reduz em 20% o cooldown global de reposicionamento dos heróis. |

### Sanctuary — Santuário
| ID | Nome | PT-BR | Efeito |
|---|---|---|---|
| crown_of_the_fallen | Crown of the Fallen | Coroa dos Caídos | +30% HP máximo inicial da torre. |
| eternal_ember | Eternal Ember | Brasa Eterna | +30% dano da torre enquanto estiver abaixo de 50% do HP máximo. |
| sanctuary_stone | Sanctuary Stone | Pedra do Santuário | Ao derrotar um chefe, restaura 15% do HP máximo da torre viva. |
| last_bastion | Last Bastion | Último Bastião | +50% frequência de ataque da torre enquanto não houver herói recrutado vivo. |

### Arcane — Arcana
| ID | Nome | PT-BR | Efeito |
|---|---|---|---|
| ancient_grimoire | Ancient Grimoire | Grimório Ancestral | +25% dano de cartas Active Offensive, impactos e pulsos. |
| astral_prism | Astral Prism | Prisma Astral | +20% raio de cartas ativas direcionadas por área. |
| runic_talisman | Runic Talisman | Talismã Rúnico | +10 pontos percentuais de Skill CDR de todos os heróis. |
| echo_of_eternity | Echo of Eternity | Eco da Eternidade | +25% duração de áreas persistentes e buffs temporários de cartas ativas. |

### Soul — Espiritual
| ID | Nome | PT-BR | Efeito |
|---|---|---|---|
| soulbound_ring | Soulbound Ring | Anel das Almas Vinculadas | +25% XP coletiva recebida pelos heróis. |
| ashen_lantern | Ashen Lantern | Lanterna das Cinzas | −10% capacidade necessária de cada Soul Bar, sem modificar Ashes obtidas. |
| pact_of_rebirth | Pact of Rebirth | Pacto do Renascimento | +40% peso das categorias Hero Recruitment e Soul Contract. |
| soul_of_the_ancients | Soul of the Ancients | Alma dos Ancestrais | +15% ATK adicional dos heróis vivos no nível 5. |

## 4. Contratos de efeito e integração
- Usar modificadores centralizados de atributos, nível, cartas, maestrias e relíquias; não duplicar fonte, efeito ou multiplicador. Valores fracionários preservados. Ordem geral aditiva e limites combinados aprovados em [Mastery Tree 3.0](mastery-tree.md); auditar escopos/integração legada antes de implementação. Frequência de ataque ≠ redução percentual de intervalo; ATK SPD atua nos básicos e Skill CDR exclusivamente na habilidade especial.
- Efeitos de herói abrangem instâncias recrutadas presentes e futuras. Invocações não são heróis recrutados: não recebem efeitos exclusivos de herói ou Phoenix diretamente; herança de atributos de invocação segue contrato próprio, sem duplicar modificadores. Melee/ranged decorre do ataque básico cadastrado. Demon Hunter's Sigil atua no dano de heróis contra chefes, não em carta do jogador ou torre; Blade e Eye somente básicos.
- Bloodstained Banner e Eternal Ember avaliam razão HP atual/máximo após mudanças de HP/atributos; condições estritas abaixo de 40% e 50%, respectivamente. Black Iron Idol e Soul of the Ancients dependem do nível atual 5, não do despertar permanente. Last Bastion conta heróis recrutados vivos, não invocações. Reavaliar em transições de estado, sem somar bônus a cada frame.
- Ashen Chalice multiplica cura recebida normal em 1,25, inclusive cartas de cura, respeitando máximo; não amplificar cura integral de level up nem restauração fixa de Phoenix. Sacred Devotion modifica cura produzida por skill de herói, distinta de cura recebida; composição a validar.
- Heart of the Phoenix intercepta dano fatal antes de morte lógica, de forma atômica, consome uma carga global, mantém nível/XP/buffs/estado vivo e fixa HP atual em 30% do máximo. Não gerar morte, drop, ressurreição, invencibilidade adicional ou reset de cooldown; próximo dano fatal pode matar normalmente. Em mortes simultâneas, ordem determinística do resolver decide qual primeiro herói recebe proteção. Não proteger torre, invocação ou morto anterior. Reset apenas na próxima run.
- Forgotten Hourglass aplica redução de 20% ao cooldown global de reposicionamento (5 s baseline isolado → 4 s); não altera cooldown da skill, recuperação de movimento ou intervalo de ataque. Cooldown inicia somente em reposicionamento válido.
- Crown of the Fallen aplica bônus na preparação e HP inicial cheio do novo máximo; não é cura periódica. Sanctuary Stone é exceção explícita à regra de ausência de cura automática pós-chefe: na morte lógica única de chefe válido, torre ainda viva recupera 15% do máximo, limitada ao HP máximo. Não restaurar torre destruída nem alterar precedência da derrota simultânea. Não curar outros heróis. Last Bastion perde efeito ao reencarnar herói.
- Ancient Grimoire multiplica dano de cartas ofensivas em 1,25, incluindo valores específicos contra chefes e pulsos; não afeta ataques de heróis/torre. Astral Prism multiplica raio em 1,20, preservando correspondência entre mira e geometria de hit/cura (área circular ×1,44); não afeta habilidades automáticas ou Tower Restoration sem mira. Exemplo Meteor Shower com ambas: 5 → 6,25 dano, 100 → 120 px raio.
- Echo of Eternity multiplica duração em 1,25 sem alterar dano/cura por pulso, frequência ou cooldown; duração em tempo de simulação ativo, manter pulsos periódicos no intervalo original até o último pulso que caiba na duração modificada, sem criar pulso parcial adicional (convenção inicial a validar). Ex.: Inferno 6 → 7,5 s, sete pulsos inteiros a cada 1 s. Efeitos instantâneos não ganham duração. Pausa não consome tempo. Sem novos status negativos no Lightweight Enemy System.
- Soulbound Ring usa XP fracionária/acumulador e mantém crédito coletivo igual por herói elegível, incluindo chefes, compatível com Soul Growth; não creditar retroativamente. Ashen Lantern altera apenas limiar da Soul Bar, nunca saldo, drop ou valor de Ashes; multiplicar a capacidade base de cada nível (incluindo incremento), não reduzir progressivamente o limiar anterior. Manter cálculo exato/fracionário ou regra equivalente para preservar excedente e evitar limiar zero; baseline 10/+10 vira 9/18/27...; UI da barra sem números. Pact of Rebirth multiplica pesos das duas categorias por 1,40 antes de normalização com pesos contextuais, sem garantir oferta, alterar tiers condicionais ou desbloqueios da loja.
- Nenhuma relíquia altera atributos dos inimigos, introduz status negativos nos comuns ou modifica a regra de ausência de hordas durante chefes.

## 5. Combinações de referência (não presets)
| Build | Relíquias | Objetivo |
|---|---|---|
| Veteran Army | Soulbound Ring, Soul of the Ancients, Black Iron Idol, Heart of the Phoenix | Evoluir e preservar heróis veteranos. |
| Arcane Overlord | Ancient Grimoire, Astral Prism, Echo of Eternity, Ashen Lantern | Frequência e impacto de cartas ativas. |
| The Last Sanctuary | Crown of the Fallen, Sanctuary Stone, Eternal Ember, Last Bastion | Defesa e recuperação da torre. |
| Demon Hunters | Demon Hunter's Sigil, Blade of the Fallen, Runic Talisman, Heart of the Phoenix | Combate contra chefes com foco melee e skills. |

Sinergias emergem naturalmente; não adicionar bônus artificiais de conjunto.

## 6. Interface e feedback
Aba Relics: slots equipados no topo, coleção abaixo, contador descobertas/total, filtro opcional por especialidade, detalhes de item selecionado (nome, ícone, especialidade, efeito, estado), Equip/Unequip, slots vazios/bloqueados, impedir equipar não descoberto/duplicata/acima do limite. Coleção não descoberta em silhueta ou estado Undiscovered; não expor probabilidades nem contador de proteção. Permitir remover item para liberar slot. Indicador de novidade após descoberta, destaque New Relic Discovered no próprio baú do chefe (sem modal adicional) e na tela de resultados. Não afirmar que item já foi registrado antes da confirmação; não equipar durante a recompensa. Feedback discreto de ativação para efeitos relevantes (especialmente Phoenix), sem pausar combate. Ícones do protótipo anterior são referências, não assets oficiais; layout final com designer, direção neutra e ação laranja, localização conforme projeto.

## 7. Estimativa de coleção
Com primeira descoberta garantida, p=0,40 e garantia após duas falhas, número esperado de baús elegíveis por descoberta seguinte = 1 + (1−p) + (1−p)² = 1,96. Para 20 itens, E = 1 + 19 × 1,96 = 38,24 chefes elegíveis derrotados (aprox. 39 ao arredondar para cima). Mínimo 20, máximo 58 baús elegíveis sob as regras, assumindo catálogo constante e confirmações válidas. Exemplo hipotético: 75% das tentativas derrotam Greater Boss, média de 15 min por tentativa → aproximadamente 51 tentativas em expectativa e 12,7 h. Não é previsão de playtest; sucesso, duração e chance devem ser medidos para evitar grind excessivo.

## 8. Validação e implementação futura
Testar 20 IDs e efeitos reais individualmente e em combinações, loadout válido, snapshot, heróis futuros, condições de HP/nível/equipe, precisão de raio/pulsos, cooldown independente, limites de modificadores, Phoenix atômico (incluindo hits simultâneos), Sanctuary Stone sem ressuscitar torre, XP coletiva, Ashen Lantern sem alterar saldo, pesos sem garantias. Testar descoberta exclusiva em Greater Boss, primeira garantida, falhas/pity persistentes, coleção completa, ausência de duplicatas, confirmação idempotente, derrota normal e nenhuma aplicação na run em que descobriu. Hero Lab deve permitir experimentar qualquer relíquia e combinações independentemente da coleção real, inclusive resetar carga de teste, com mesmos resolvers e sem modificar coleção, pity, slots, loadout real, saldo, recordes ou progresso. Medir impacto sobre economia, DPS, sobrevivência, duração e desempenho. Implementação, assets, validação dos caps globais e da composição de modificadores, calibração dos custos dos slots e regras de abandono/crash continuam pendentes; aprovação de design não equivale a entrega técnica.

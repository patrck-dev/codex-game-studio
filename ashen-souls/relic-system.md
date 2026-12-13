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


## 9. Estratégia operacional P11 e baseline P11.1 (13/12/2026)

P10 aceita funcionalmente pelo desenvolvedor; pendência visual de quatro folhas de World Events não bloqueia P11. Subdivisão proposta para reduzir risco sem duplicar trabalho: P11.1 catálogo, coleção, loadout, sorteio e persistência isolada; P11.2 20 efeitos reais e composição; P11.3 integração Greater Boss, três nós de slot, UI Relics e gate final. Somente P11.1 autorizada ao enviar o prompt. Todas as entregas exclusivamente em perfil descartável; nenhuma ativação/migração de produção. Modelo Astra Médio para P11.1/P11.2; Sol Médio para P11.3, escalar somente conflito material.

### Política de descoberta e encerramento — proposta para aceite ao enviar o prompt

Resolver o resultado do baú elegível uma única vez no fluxo de morte lógica/baú P08.4, usando identidade estável de run e baú e RNG do diagnóstico; apresentar resultado fixo, sem reroll. A confirmação válida aplica item (se sorteado), estado da primeira tentativa elegível e contador de falhas ao ledger temporário da run atomicamente/idempotentemente com a confirmação, não ao saldo permanente durante combate. O registro citado no §2 corresponde, neste baseline, à confirmação no ledger pendente. Consolidar coleção e contador juntamente com os demais deltas no commit terminal elegível P01, inclusive derrota normal posterior, sem writer paralelo. Abandono/crash antes de terminal confirmado descarta deltas pendentes; preservar coleção, loadout e pity anteriores e reservas pagas conforme P01/P04; após commit confirmado, recarga preserva resultado único. Falha de escrita/retry/reload/backup seguem mecanismo já validado e recibo por ciclo/run, nunca novo sorteio por retry. Não implementar retomada de combate ou autosave durante run. Baú não confirmado/cancelado não conta, sem descoberta/contador; nenhuma descoberta/efeito para a run que a concedeu. Preservar recompensas garantidas do Greater. Esta decisão proposta explicita a compatibilidade com a política P01 de abandono/crash e substitui eventual leitura de gravação permanente na confirmação do §2, mediante aceite ao enviar prompt. Não alterar política P01 nem inferir direitos por morte antiga de chefe, descoberta histórica ou save legado.

### P11.1 — Fundação isolada

Implementar catálogo orientado a dados com exatamente os 20 IDs estáveis de §3, cinco especialidades editoriais, textos EN/PT-BR e metadados de efeito; não inventar IDs/atributos/itens nem implementar os efeitos ainda. Serviço único de coleção (IDs únicos descobertos), loadout (IDs únicos, somente descobertos e dentro do limite de slots) e capacidade derivada das aquisições de slot da Mastery Tree (1 inicialmente, até 4); preservar ordem estável, permitir vazios, rejeitar inválidos sem truncamento/silent reset. Perfil descartável inicia coleção vazia, pity zero, um slot, loadout vazio. Sem inferir relíquias ou slots de compras antigas. Equipar/remover apenas Santuário antes de preparação; alterações atômicas com leitura de retorno e rollback pelo serviço P01/P09. Capturar loadout imutável ao iniciar preparação antes da reencarnação, não reconsultar perfil mutável durante run; nenhuma troca/autoequipamento, descoberta não muda snapshot. Preparar interface mínima de diagnóstico/fixtures, não UI final. Hero Lab usa configuração local isolada de quaisquer IDs/combinações até quatro, sem aquisição, alteração de slots/loadout real, pity, saldo ou progresso; nenhum efeito real nesta etapa.

Serviço puro de decisão de descoberta, elegibilidade e pity, testável por RNG controlado: somente Greater Boss regular de duas caveiras/Depth III, não outros chefes/eventos/cartas/loja/Lab; primeira confirmação elegível quando há itens não descobertos garante uma descoberta, depois p=0,40, após duas falhas elegíveis consecutivas próximo garante; sucesso zera contador, falha incrementa até 2. Escolher uniformemente entre IDs ainda não descobertos; máximo 1, catálogo completo não sorteia, não altera pity, não substitui recompensa. Fixar resultado por run/baú em diagnóstico, não resorteio ao reabrir, confirmar repetidamente ou retentar commit. Confirmar aplica delta pendente e terminal consolida conforme política acima. Validar invariantes do snapshot/recibos, IDs conhecidos, contador válido, capacidade e loadout; estados inválidos bloqueados com mensagem, sem apagar progresso. Reutilizar writer/snapshot/recuperação P01/P09, schema experimental versionado se necessário apenas fixtures compatíveis; nenhuma leitura, cópia ou escrita de save real, nenhum novo caminho de produção ou execução do escritor de migração P09.4. P11.1 usa testes sintéticos/fixtures de perfil/baú/terminal, sem habilitar recompensa de relíquia no baú real do playtest, sem liberar as três compras de slot ou efeitos, sem fazer itens descobertos sem efeito acessíveis na jornada normal. Slots 2–4 exercitados apenas por fixtures de direitos sintéticos, sem cobrar 1.950 Ashes nesta etapa.

Gate: catálogo 20 IDs, primeira garantida, 40% via RNG controlado, duas falhas e garantia, reset, não duplicatas, coleção completa, rejeições de elegibilidade e baú repetido/cancelado, terminal normal inclusive derrota e abandono/crash pré-terminal, recarga/rollback/retry idempotente, loadout/slots/snapshot e Lab isolado. Usar fixtures e testes existentes, sem repetir auditoria, regressões amplas, builds/export/benchmarks; até 30 s por execução quando aplicável. Resumo até 150 palavras, sem relatório formal/publicação pelo Codex. P11.2 e P11.3 requerem aceites posteriores. Não declarar relíquias funcionalmente implementadas até seus efeitos reais e integração.

### Gates posteriores

P11.2 implementará 20 efeitos pelo resolver compartilhado P02/P09, preservando compatibilidade legada e composição aditiva de novas fontes elegíveis; testar Phoenix interceptação fatal única, Sanctuary Stone sem ressuscitar torre, limites, condições, efeitos de carta/XP/Soul Bar/pesos e herança de invocações. Resolver diferenças materiais do catálogo/escopo antes de mudar matemática. P11.3 conectará baú Greater, descoberta/resultado/terminal, UI Relics e três compras de slots reais em cadeia 250/600/1.100 Ashes, somente com efeitos aprovados. Validar todas as interações integradas e UI EN/PT-BR, sem duplicar testes anteriores. Não antecipar Bestiary, UI geral, Demon Lord ou migração real.


## 10. P11.1 — Validação técnica da fundação (13/12/2026)

Conforme resumo do Codex, catálogo com 20 relíquias e metadados EN/PT-BR, coleção sem duplicatas, equipamento apenas de itens descobertos, snapshot imutável e capacidade 1–4 exercitada em fixtures. Elegibilidade Greater, primeira descoberta garantida, chance base 40%, garantia após duas falhas, confirmação única, consolidação terminal, rollback, recarga, backup, abandono, crash e isolamento Hero Lab relatados como validados. Teste local: tests/relic_foundation.gd, ASHEN_FIXTURE_ROOT em raiz descartável. Parecer favorável ao aceite da fundação no ambiente isolado, sem inspeção independente do arquivo/runtime. Efeitos, descobertas em jornada e compras dos slots adicionais ainda não habilitados. Aguarda aceite explícito da P11.1; P11.2/P11.3 não autorizadas. Manter política terminal e reutilizar evidências existentes; nenhuma migração real.


## 11. P11.1 — Aceite e autorização P11.2 (13/12/2026)

O desenvolvedor aprovou expressamente a fundação P11.1 conforme resumo de validação. Mantêm-se snapshot imutável, ledger temporário e consolidação terminal da descoberta/pity conforme §9, sem escrita de progresso parcial em combate. P11.2 autorizada exclusivamente no diagnóstico isolado: implementar os 20 efeitos exatamente conforme §§3–4, com sinergias §5 e contrato matemático de Mastery Tree §§8–8.1 e aceite P09.2. Sem alterar catálogo, custos, condições ou regras de descoberta. Nenhum baú concede relíquia na jornada normal e os três nós de slot permanecem reservados até P11.3.

### Integração dos efeitos

Reutilizar catálogo/serviços P11.1, resolver tipado P02/P09, P07 (cartas), P06 (XP/nível), P08 (morte lógica de chefe) e pipeline de dano/cura. Diagnóstico no Hero Lab e jornada isolada com loadouts sintéticos de até quatro IDs válidos, snapshot capturado antes da reencarnação. Permitir experimentar qualquer relíquia no Lab independentemente da coleção, reset de carga exclusivamente diagnóstico. Sem troca no combate da jornada, descoberta, autoequipamento ou mutação de perfil real. Efeitos presentes e futuros da classe, incluindo recrutas de cartas, baús e fila. Invocações não contam como heróis recrutados, não recebem modificadores exclusivos diretamente; manter herança legada de atributos por snapshot uma vez, sem novo benefício para invocação sem especificação.

Aplicar novos modificadores uma vez por fonte/escopo/estágio, aditivos quando mesmo atributo e escopo, preservar compatibilidade matemática legada aprovada sem editar baseline ou hardcode por classe. Recalcular em mudança de estado, não por frame; condições estritas HP <40%/50%, nível atual 5, zero heróis recrutados vivos. Distinguir básico melee/ranged cadastrado, skill, dano contra chefe, torre, cartas ofensivas, raio direcionado, cura produzida/recebida e XP. Demon Hunter's Sigil não afeta torre/cartas; Blade e Eye não afetam skills. Preservar captura de projéteis/áreas e timing de modificadores vigente. Respeitar caps combinados: Skill CDR 50%, redução de dano 60%, redução Soul Bar 30%, piso reposicionamento 2 s e básico 0,20 s; caps individuais legados aplicáveis, escudos/recovery 0,5 s e cadências independentes intactos. Não introduzir status negativos ou alterar atributos dos inimigos.

Heart of the Phoenix: interceptar dano fatal no pipeline existente antes da morte lógica, consumir atomicamente uma única carga global por run, HP atual exatamente 30% do máximo, preservar nível/XP/buffs/cooldowns; não emitir morte, drop, ressurreição, invencibilidade ou cura adicional. Ordem determinística existente para múltiplos hits fatais; proteger somente heróis recrutados vivos, sem reativar carga por recruta. Ashen Chalice não amplifica Phoenix nem level up. Sanctuary Stone: aplicar cura única de 15% do HP máximo da torre viva na morte lógica de chefe válido, não na confirmação do baú, respeitar precedência de derrota simultânea; não ressuscitar torre ou aplicar a comum/objetivo de evento. Não antecipar Demon Lord. Crown inicia torre cheia no máximo efetivo; Last Bastion desativa quando primeiro herói recrutado vivo se materializar. Preservar cura/HP residual e demais regras de dano aprovadas.

### Casos de referência do gate

- Usar cada um dos 20 IDs individualmente em comportamento observável, testar quatro combinações de §5 como loadouts diagnósticos (sem criar presets ou bônus de conjunto). Priorizar casos de fronteira e efeitos negativos de escopo; reutilizar fixtures e evitar produto cartesiano das 20 relíquias.
- Knight no exemplo documentado da Mastery Tree: base 2 +1 Greater Strength, nível 5 +40%, 3 Warrior's Might +30%, Soul of the Ancients +15% = 5,55 ATK, sem outras fontes. Bloodstained Banner entra como nova fonte aditiva de ATK sob condição.
- Meteor Shower: base dano 5, Spell Power I/II +20%, Ancient Grimoire +25% = 7,25; raio base 100, Expanded Magic +10%, Astral Prism +20% = 130 px; mira e hit/cura correspondentes. Echo: Inferno 6 s → 7,5 s, sete pulsos inteiros a cada segundo, sem impacto t=0 ou pulso parcial; respeitar pausa e renovação de buff. Não estender skills automáticas ou eventos. Cura produzida e recebida são escopos distintos; validar Sacred Devotion + Ashen Chalice sem duplicar multiplicador e sem ultrapassar HP máximo.
- Tactical Command IV (−1,2 s) com Forgotten Hourglass: (5−1,2)×0,8 = 3,04 s, piso 2 s, recovery independente. Soul Attunement I/II (−10%) + Ashen Lantern (−10%) = redução 20% sobre cada limiar base; 8/16/24/...; Ashes e excedente preservados. Soul Wisdom +15%, Soulbound Ring +25% e três Soul Growth +60% = +100% XP coletiva base, 1→2 XP, 10→20 XP sem outras fontes. Preservar precisão fracionária quando aplicável. Pact multiplica pesos 10/15 de recrutamento/contrato para 14/21 antes de contextualização/normalização (sem outros fatores), sem garantir oferta, mudar tier ou alterar loja. 
- Verificar paridade Hero Lab/jornada, recrutas futuros, snapshots, ausência de progresso Lab, ausência de efeito de relíquia não equipada e reset por nova run. Testes dirigidos dos caps e fronteiras HP, nível e equipe; vida/escudo/morte/XP e derrota simultânea, uma carga Phoenix, morte única de chefe, pulsações/pausa, pesos sem garantia. Comparar somente consumidores legados afetados; conflito material de escopo, caps ou composição: reportar cenário, antes/depois e proposta, não alterar silenciosamente nem afirmar aceite completo.

P11.3 integra baús, UI, slots, descoberta e validação final após aceite explícito dos efeitos. Sem migração real. Testes focados até 30 s por execução quando aplicável, sem nova auditoria, build/export/benchmark amplo, ou reexecutar P11.1 para produzir relatório. Resumo no chat até 150 palavras, com cobertura dos 20 IDs, sinergias, pendências e playtest; sem publicação pelo Codex.


## 12. P11.2 — Validação técnica dos efeitos (13/12/2026)

Conforme resumo do Codex, 20/20 efeitos individuais e 4/4 combinações de referência passaram em perfis descartáveis, com sinergias de maestrias, níveis e cartas, carga única da Fênix, prioridade da derrota da torre, snapshots e paridade Hero Lab/jornada. Regressões direcionadas de cartas, baús e maestrias passaram. Launcher PT-BR iniciado headless; playtest visual manual pendente. Hero Lab → Relíquias: selecionar até quatro e Aplicar e reiniciar arena. Jornada isolada: tools/playtest_p04.gd -- --locale=pt_BR --stock-fixture "--relics=ancient_grimoire,astral_prism,echo_of_eternity,ashen_lantern". Saves reais intactos segundo relato. Parecer favorável ao aceite técnico, sem inspeção independente do runtime e sem afirmar validação visual. P11.3 aguarda autorização: integrar descoberta em baús Greater, slots reais e UI, confirmar política terminal e aproveitar evidências anteriores sem repetir testes aprovados. Nenhuma migração real autorizada.

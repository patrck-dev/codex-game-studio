# Ashen Souls · P02.2 — Attribute Resolver e equivalência legada

**Implementado e validado isoladamente.** O comparativo executou 140 casos e 6.127 verificações. Nenhuma divergência excedeu as tolerâncias. O maior erro absoluto observado foi `5,6843418860808e-14`. A integração à Run e ao Hero Lab permanece pendente de aprovação na P02.3.

[Matriz estruturada por classe, variante, maestria e cenário](p02-2-matriz-equivalencia.json) · [Baseline congelado da P02.1](p02-1-baseline-equivalencia.json)

## Arquitetura e arquivos

| Arquivo | Responsabilidade |
| --- | --- |
| `scripts/combat/attribute_resolver.gd` | `AttributeResolver.resolve()`, `Reference`, `Modifier`, `Bounds` e `Resolution`. Núcleo tipado e sem dependências de cena, tempo, persistência ou runtime. |
| `scripts/combat/legacy_attribute_adapter.gd` | `resolve_hero`, `resolve_tower`, `resolve_reposition`, descritores copiados, frequência nominal, conversão proporcional de carga e snapshot de herança da invocação. Lê `HeroConfig`, `HeroSkill` e `MasteryUpgrade` como entradas, com referências explícitas de torre. |
| `tests/attribute_resolver.gd` | Comparação por valores lidos do baseline congelado, casos sintéticos, tolerância, diagnósticos e emissão de uma matriz por caso. |
| `AGENTS.md` | Dois itens documentais atualizados, com os trechos descritos abaixo. |
| `.gd.uid` gerados pela importação | Identidade Godot dos dois scripts e do teste novos. |

O núcleo recebe um mapa numérico tipado de referência, copia-o e torna essa cópia somente leitura. Sua saída é independente. O adaptador parte de fichas de classe, tier, raridade e ações de origem ou dos cinco valores de referência da torre. Não chama `HeroLoadout._resolve`, `MasteryProgress.effective_hero`, `apply_tower` nem `MasteryUpgrade.apply_modifier` para calcular os resultados. Então devolve atributos e cópias separadas de básico e skill. As ações compartilhadas não são modificadas. `hits`, `limit` e o ATK da torre conservam a representação inteira na saída legada. O núcleo calcula atributos contínuos em float. O baseline não foi regravado. Os 76 hashes de insumos registrados pela P02.1 passaram sem diferenças.

## Contrato dos modificadores

A identidade é a tupla de **fonte, aplicação, escopo e campo**. Duplicatas idênticas são descartadas. Colisões de identidade com operação, valor ou precedência diferentes são rejeitadas e listadas como conflito. IDs de aplicação distintos permitem stacks intencionais; campos ou escopos distintos permitem efeitos legítimos da mesma fonte. O núcleo não cria stacks de gameplay nem seleciona buffs ativos. Uma entrada inelegível não participa da composição.

Os escopos são `ATTRIBUTE`, `BASIC` e `SKILL`. A ordenação é por escopo, campo, estágio, precedência numérica, fonte e aplicação. Dentro de cada estágio, as operações sequenciais precedem os percentuais agrupados. Para SETs concorrentes com identidades diferentes, a ordem define o último valor. Referências e magnitudes não finitas, campos desconhecidos, intervalos compostos inválidos e limites malformados produzem diagnósticos. Se um estágio produzir valor não finito ou um denominador inválido, o campo conserva o último valor válido e o resultado sinaliza erro. O adaptador só materializa as ações se a resolução de herói estiver sem erros.

| Operação | Semântica |
| --- | --- |
| `ADD` | Soma absoluta ao valor do estágio. |
| `REFERENCE_PERCENT` | Soma a fração da referência imutável, mesmo se um estágio já alterou o valor corrente. |
| `MULTIPLY` e `SET` | Multiplicam ou substituem o valor pela magnitude explícita na ordem declarada. |
| `ADD_PERCENT` | Soma fontes elegíveis do mesmo campo, escopo e estágio e aplica `×(1+soma)` uma vez. |
| `FREQUENCY` | Divide o intervalo por `1+soma dos bônus de frequência`. |
| `INTERVAL_REDUCTION` | Multiplica o intervalo por `1−soma das reduções diretas`. |
| `SECONDS_REDUCTION` | Subtrai segundos absolutos de um intervalo. |
| `Bounds` | Limita o valor após a composição. A configuração tem escopo e campo explícitos. |

O adaptador usa estágio de classe/raridade, globais, individuais e condições. Preserva a ordem do catálogo para as maestrias de uma classe. Fatores de frequência ou multiplicadores legados em estágios distintos continuam sendo distintos. Os 33 IDs globais e os 56 individuais foram verificados. Economia, ofertas, chances, capacidade e estoque seguem onde estão. Nenhum custo, requisito ou efeito E10 foi redefinido.

## Equivalência medida

| Grupo | Casos | Resultado |
| --- | ---: | --- |
| Catálogo de 89 IDs | 1 | Inventário e valores globais conferidos. |
| 14 heróis × Legacy/Common/Rare/Epic | 56 | HP, ATK, MOVE, detecção, alcance, velocidade de projétil, intervalo, frequência, CDR calculado e descritores no baseline. |
| Cadeias completas com globais | 14 | Um conjunto por classe, em Common, com parâmetros efetivos do baseline. |
| Globais isoladas de herói | 5 | Cinco efeitos no Mage Common, sem mistura de fontes não auditadas. |
| Maestrias individuais | 56 | Campo antes/depois por ID, escopo do efeito e campos vizinhos preservados. Os sete efeitos E10 estão incluídos. |
| Torre | 5 | Referência, três compras separadas e combinação. HP, ATK inteiro, intervalo, frequência, raio e velocidade de flecha. Sem HP corrente no resultado. |
| Casos matemáticos e de contrato | 3 | Condições/caps legados e herança, composição futura e caps sintéticos, determinismo/deduplicação/entradas inválidas. |

Assassin manteve **1,239669 s** após especialização e Quick Hands. Anthem de 25% produz ritmo nominal de **0,991736 s** enquanto ativo. O adaptador devolve o intervalo permanente e o fator de relógio separadamente. O consumidor deve continuar avançando o cooldown restante ao ritmo vigente, inclusive quando o buff termina. Nos demais cenários obrigatórios, o Lancer manteve **99 px/s**, o Archer **422,4 px/s** e o Mage **5,06 ATK**.

Os testes sintéticos reproduziram Knight **5,55 ATK**, Meteor Shower **7,25**, raio **130 px** e intervalo **0,8 s** após redução direta de 20%. O teste seguinte combinou redução com frequência por `0,8/1,2`. Um coeficiente de escopo aplicado após percentuais também foi verificado. Nenhuma dessas fontes sintéticas entrou no jogo. A política híbrida entre modificadores legados e novos continua por definir antes da integração desses sistemas.

## Caps, condições e snapshots

- O legado aplica CDR total de **25%**, redução de stagger de até **25%** somente quando elegível e piso de drag **0,1 s**. Não impõe piso global de 0,20 s ao básico. O CDR usa a skill, sem interferência no intervalo ou relógio básico. A conversão de carga usa o percentual do cooldown anterior para calcular o restante no cooldown novo. O contador e o rearme continuam no consumidor.
- Os caps futuros de **50%** de CDR, **60%** de redução, **30%** de Soul Bar, **2 s** de drag e **0,20 s** de intervalo básico foram exercitados somente com `Bounds` sintéticos. A redução de stagger não foi convertida em redução genérica.
- O adaptador recebe os valores de Blessing e Anthem já selecionados pelo runtime. As regras atuais de aplicação, força, substituição, renovação e expiração permanecem com os status. Dano residual, escudo restante, cura efetiva, HP atual, animações e clocks não são administrados pelo resolver. Os campos de cura e escudo da skill foram comparados com a configuração congelada.
- A cópia de cada ação mantém primário, secundário, raio, alcance, largura, ângulo, limite, hits, intervalos, duração, magnitude e potência. Os consumidores atuais continuam capturando potência no momento previsto em projéteis, áreas, Twin Strike e casts retardados. A herança de invocação foi exercitada como snapshot de HP máximo e ATK efetivo do dono. Uma nova bênção mudou a nova captura, sem alterar a anterior. Os buffs próprios do esqueleto e a exceção de Nature’s Grasp contra o chefe seguem no runtime.
- Não apareceu diferença numérica não autorizada. A integração ainda precisa confirmar ordem e temporização das ações, arredondamento discreto quando novas fontes incidirem sobre o mesmo campo, aceitação do resultado em cada consumidor e ausência de duplicação de maestria ao reconstruir ficha.

## Testes e isolamento

Godot 4.7.2, perfis temporários e limite de 29 s por execução. Importação headless e `GODOT_SMOKE_OK` passaram. O comparativo produziu `GODOT_ATTRIBUTE_RESOLVER_OK` sem erros. Determinismo foi verificado também invertendo a ordem dos modificadores e repetindo a resolução. A fixture alterou uma saída e uma cópia de ação e confirmou independência das demais saídas e do catálogo. A primeira execução do teste apontou que os aliases de classe precisavam de preload explícito; a execução final passou.

As regressões legadas retornaram `GODOT_HERO_SKILLS_OK` com 56 focais, `GODOT_MASTERY_OK`, `GODOT_COMBAT_OK`, `GODOT_PROGRESSION_OK` e `GODOT_ENEMY_AI_OK`. São evidências do runtime anterior, não de combate usando o resolver novo. A busca por consumidores encontrou os scripts novos e o teste. Nenhum script atual de produção, cena, autoload, dado de combate, recurso de arte, save real ou baseline foi conectado ou alterado. Sem build, exportação, benchmark prolongado ou playtest gráfico nesta implementação isolada.

Para repetir o comparativo, usar o executável configurado em `.studio-path → config/tools.local.json`, com `APPDATA`, `LOCALAPPDATA` e diretórios XDG apontados a uma raiz descartável. Executar `--headless --path . --editor --import` e `--headless --path . --quit-after 360 --script res://tests/attribute_resolver.gd`. Cada linha da matriz contém a quantidade de verificações, o erro absoluto máximo e as falhas daquele caso. O SHA-256 local do baseline usado foi `d9d43f6b8f9a67247f4dce63136b1c1352f10eef770ef67d1f54932d3a52a2cd`.

## Alinhamento de AGENTS.md

- No item anterior sobre obrigatoriedade de uma textura estática, substituí essa exigência e a repetição final por “Preserve as animações aprovadas dos heróis e inimigos, incluindo a representação existente do chefe.” As regras de direção, orientação e ataque foram mantidas.
- No item anterior sobre retirada visual imediata, o texto agora é “Na morte lógica, invalide a entidade, interrompa IA, ataques e colisões e processe eventos e recompensas uma vez. Preserve Ashen Fade e Ashen Death na camada visual. A representação temporária da morte não participa do combate nem autoriza novos eventos ou recompensas.”

## Desempenho, rollback e P02.3

A resolução agrupa e ordena apenas as operações recebidas, com custo proporcional ao volume de modificadores e à ordenação. O adaptador cria fichas e descritores isolados. Não há trabalho adicional nos frames da run atual. Ao integrar, resolver no spawn e quando fonte ou condição relevante mudar. A taxa do relógio de Anthem é um valor que o consumidor lê; ela não exige reprocessar o catálogo a cada passo. Não foram medidos FPS, alocação ou latência de resolução em combate.

Todos os critérios isolados foram atendidos. Permanecem pendentes a validação funcional com o resolver ligado, o playtest do desenvolvedor e qualquer decisão sobre mesclar fontes legadas e novas. A P02.3 pode começar pelo comparativo em sombra de Run e Lab, depois trocar a construção de fichas de heróis e torre, depois ligar leituras de condições e parâmetros de ação. Em cada troca, validar relógios, snapshots, regressão E11, os 56 IDs individuais e o save de fixture. Fazer rollback desativando a ligação do consumidor e voltando ao cálculo atual, sem tocar em IDs ou saves. Nesta etapa o rollback de código se limita aos novos scripts e teste, pois nenhum ponto de produção foi trocado.

## Documentos e revisões

- [index.html](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/index.html) · `74a5d8fc89073e6f8e03cde893dbc2193e3ac1b1`
- [operational-development-plan.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md) · `e458ab19a8b0904b24135e2dbadce45c354629c3`
- [mastery-tree.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/mastery-tree.md) · `75b6026e6958a55e7f3ab7b7492fec3c78b2a65a`
- [hero-soul-mastery.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-soul-mastery.md) · `6cd2708046faffea101e71c3128d44daeabefe7b`
- [hero-masteries.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-masteries.md) · `7cf6483c64a512f621d13a3e611287ed7570df28`
- [hero-progression.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-progression.md) · `7a526bc7835e8ad856dd9043e96a23a7be242b88`
- [hero-skills.html](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-skills.html) · `5b2fc90f352ce17bdd2a7fa5e620774d2c11a3dd`
- [hero-basic-attacks.html](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-basic-attacks.html) · `8ac9719e5d553717d243fd258006f42746d55f4f`
- [damage-area-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/damage-area-system.md) · `1ca31b40011d538df7f854be8f4a6458b0b5349f`
- [enemy-system-2.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-system-2.md) · `be9855e5184e8861bc7001ef64c887894ff5663c`
- [p02-1-auditoria-atributos-baseline-equivalencia.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p02-1-auditoria-atributos-baseline-equivalencia.md) · `aca73d084c630bd5fe9d3fda3233f37eb8e39437`
- [p02-1-fichas-maestrias-medidas.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p02-1-fichas-maestrias-medidas.md) · `de865b7eb974eedb99b5b6edf7e01831ea8d019e`
- [p02-1-baseline-equivalencia.json](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p02-1-baseline-equivalencia.json) · `200351750ff22e19c5d409eadbc5916dae20015f`

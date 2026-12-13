# Ashen Souls · P02.1 — Auditoria de atributos e baseline de equivalência

**Auditoria concluída e aguardando aprovação.** O checkout aplica os modificadores em várias etapas. Uma troca direta para percentuais aditivos mudaria a cadência do Assassin, além de movimento, velocidade de projétil e ATK em algumas combinações. A P02.2 deve reproduzir as operações legadas antes de ativar a composição aprovada para fontes futuras.

- [Fichas dos 14 heróis, torre, 89 maestrias e 56 medidas focadas](p02-1-fichas-maestrias-medidas.md)
- [Baseline estruturado com tabelas resolvidas, medidas e SHA-256 dos insumos](p02-1-baseline-equivalencia.json)

## Estado auditado

Godot `4.7.2.stable.official.ed1daf0bf`. HEAD `1816cebde77044a26a26640a5b4c77701852ada4`, com 148 arquivos modificados, quatro removidos e 159 não rastreados na listagem inicial detalhada. O SHA de Git não identifica sozinho o runtime auditado. A fixture congela hashes SHA-256 de scripts, fichas, catálogos de ataques, árvore, cenas relevantes e testes, com fins de comparação e quebras de linha normalizadas. A execução não alterou fórmulas, catálogos de produção, recursos, economia, animação, localização ou persistência. Foram adicionados uma fixture e o JSON congelado e atualizada uma chamada obsoleta no teste de recuperação de movimento.

## Caminho da composição atual

1. `data/heroes/*.tres` e `HeroConfig` fornecem tier, pontos, parâmetros de classe e recursos visuais. `HeroLoadout._resolve` calcula os valores de classe e raridade. Os setters de classe e raridade executam a resolução; configure ambos antes de aplicar as maestrias.
2. `GameSession._configure_run` prepara cada unidade por `MasteryProgress.effective_hero`. Aplica as cinco compras globais dos heróis, a cadeia de drag à arena e `apply_tower` à torre. `HeroLab._resolve_loadout` usa o mesmo cálculo ou `apply_individual` para uma seleção isolada. A ordem de mescla é global depois individual. `MasteryUpgrade.apply_modifier` lê e escreve o campo declarado no loadout ou na cópia da ação.
3. `ArenaCombat.add_hero` popula HP, básico, skill, timers e CDR. `CombatHero` resolve o ATK e o ritmo dos buffs ao consumir, trata hit, patrulha e recovery. `HeroSkills` aplica coeficientes e geometria quando executa. `CombatHealth` resolve dano efetivo, escudo e cura. As métricas e as telas leem resultados desse caminho.
4. `HeroSkill` carrega os dois JSON de ações e mantém cache por classe. `MasteryProgress.apply_individual` faz cópias de básico e skill para loadouts modificados. `CombatProjectile` e `PersistentDamageAreas` conservam os parâmetros capturados em voo/efeito; o ataque não reavalia ATK global no alvo.

## Inventário de atributos e parâmetros

Os ranges exportados são restrições editoriais. Onde o código só valida a entrada do Inspector, esta tabela deixa o clamp runtime em aberto. `p` é o fator da classe, 0,10 nas fichas atuais. `G` é a soma inteira da família global adquirida e `I` é a operação individual do catálogo na ordem declarada.

| Atributo ou parâmetro | Referência e composição no checkout | Limites, momento e consumidores |
| --- | --- | --- |
| HP máximo e atual · pontos float | Herói `[4,7,9][tier]+pontosHP+max(0,raridade)+G_HP`, seguido de I. `CombatHero.configure` inicializa o componente; `CombatHealth._ready` parte do máximo. Torre `30 + G_TOWER_HP`. | Dano limita perda ao HP atual, zera resíduo ≤ 0,000001. Cura limita ao HP faltante e não ressuscita. HUD, IA, resultados e suporte leem o componente vivo. |
| ATK · pontos float de herói, int na torre | Herói `[2,3,4][tier]+pontosATK+max(0,raridade)+G_ATK`, segue I, depois `×(1+blessing)` em `effective_attack`. Torre `1+G_TOWER_ATK`. | Sem clamp geral posterior. ATK é consumido em `HeroSkills.attack/special` e no disparo da torre. Fração preservada na simulação. Swing, multi-hit, pulso e explosão aplicam coeficiente no escopo. |
| Frequência e intervalo básico · Hz derivado, float s | `Tperfil/(1+pontosSPD×p)`, seguido de I. Relógio `_cooldown -= delta×(1+anthem)`, `HeroSkills.basic_attack` rearma o intervalo resolvido. Torre `2/(1+G_TOWER_SPEED_PERCENT/100)`. | Herói e torre saturam o relógio em 0 e usam tolerância de atividade. Não há piso geral de 0,20 s; a faixa de referência exportada começa em 0,05 s. Frequência estacionária = `1/Tefetivo`; ações e passo discreto limitam a cadência observada. |
| Velocidade de perseguição · float px/s | `MOVEperfil×(1+pontosMOVE×p)+MOVEperfil×p×G_MOVE`, segue I. | `CombatHero._advance_ai` limita o passo pela distância até o alcance; colisão e recovery restringem o movimento. Patrulha lê `patrol_speed=24 px/s` e `patrol_interval=2 s` da ficha com sorteio 65–145%, raio 260 e retorno a 65% do raio. Essas propriedades ficam fora do bônus MOVE atual. |
| Alcance de ataque/lançamento · float px | `alcancePerfil×(1+pontosALC×p)+alcancePerfil×p×G_REACH`, segue I. `HeroSkill.attack_reach` aplica `reach/alcancePerfil` quando `reach>0`, depois `reach_multiplier`; `CIRCLE` retorna `radius`. | Básico, targeting e geometria de cone/faixa usam o valor efetivo, com tolerância 0,001 no targeting. Raio de impacto, raio de suporte e largura são campos próprios. Torre: 160 px do centro para escolher alvo vivo. |
| Detecção · float px | Heróis 420 px, `HeroConfig.detection_radius`. Comuns 120 px e busca a cada 0,20 s em `LightweightEnemyProfile`. Boss provisório 180 px. Distância máxima dos heróis à torre configurada em `ArenaCombat` (700 px). | `CombatHero._detect_enemy`, grupo leve e `CombatBoss` usam critérios distintos. Alcance de ataque não aumenta detecção nem raio de patrulha. Sem maestria de detecção no catálogo atual. |
| Velocidade de projétil · float px/s | Archer 320, demais perfis com projétil 240; torre 300. Classes não melee recebem `V×(1+p×G_PROJECTILE)`, seguido de I. | `ArenaCombat._fire_projectile` captura velocidade, dano e destino. `CombatProjectile.advance` gera passo `speed×delta`; alvo móvel atualiza destino e alvo perdido cancela, salvo frasco fixo. Os clamps exportados não limitam o efetivo depois de maestria. |
| Skill CDR, cooldown, carga · float fração/s | `CDR=clamp(mastery_cdr+lab_cdr_classe,0,0.25)` em `add_hero`. `CombatHero.set_skill_cdr` reaplica o mesmo teto, preservando a proporção da carga. `CD=baseSkill×(1−CDR)`; carga `clamp(1−restante/CD,0,1)`. | Começa com `special_remaining=CD` (carga zero). Rearma no cast válido e decai pelo delta normal em `HeroSkills.advance_hero`. O Lab pode forçar cast, editar CDR e carga; a run padrão não injeta CDR experimental. ATK SPD não reduz skill. |
| Reposicionamento · float s | `max(0,1 s; 5 s−G_DRAG_TENTHS/10)`. Quatro compras de 0,3 s levam a 3,8 s. | `ArenaCombat.try_reposition` aplica após drop válido, compartilhado pela arena. O relógio da simulação reduz até zero. Arrastar não altera cooldowns individuais ou o recovery. |
| Recovery, hit, stagger · float s/fração | Recovery autônomo 0,5 s, Twin Strike a partir do último hit ou cancelamento válido. Hit 0,5 s e stagger 1 s; a redução experimental só na proteção, `clamp(...,0,0.25)`, 0 na run. | `HeroSkills` e `CombatHero.finish_combat_action` armam recovery; `advance_movement_recovery` reduz movimento. O básico e o cast podem ocorrer durante recovery se elegíveis. `can_start_action` bloqueia novo início enquanto um hit ou ação pendente impede. |
| Coeficientes de dano · float × | `HeroSkill.damage`, `secondary` e `magnitude` têm significado conforme ação. Básico e skill têm tabelas próprias. Primário e secundários são distintos. `MasteryUpgrade` faz ADD, MULTIPLY ou SET no campo escolhido. | `HeroSkills` aplica o coeficiente de execução, impacto ou pulso uma vez sobre a potência capturada. `CONE/LINE` limitam geometria e hit count; explosão MISSILE conta até `limit` secundários além do primário. Sem clamp único de multiplicador. |
| Cura produzida e recebida · pontos float | Cleric parte de `HPmáx do receptor×magnitude`; 15% ou 18% com a compra. Não há atributo genérico de taxa produzida/recebida no checkout. | `HeroSkills.special(HEAL)` busca heróis vivos no raio, inclui o lançador e exclui a torre. `CombatHealth.heal` limita a `min(pedido,faltante)`. Manter escopos distintos para fontes futuras. |
| Escudo e redução · pontos/segundos/fração float | Paladin `HPmáx do receptor×magnitude` (20% ou 25%) por 4 s. `CombatHealth.take_damage` absorve primeiro `min(escudo,dano)`, então aplica `(dano−absorvido)×(1−redução residual)`. | Escudo renova duração com maior entre restante/novo, sem soma; conserva dono se o remanescente vence. Zera no consumo ou expiração. `CombatHealth` não limita genericamente a fração no setter; a origem de stagger limita a 25%. Sem fonte padrão de escudo/cura da torre nas skills. |
| Raio, largura, ângulo e limite · float px/graus, int de alvos | `HeroSkill.radius,width,angle,limit` são específicos da ação. `MasteryUpgrade` converte `limit` com `int`; o catálogo atual usa valores integrais. | `in_radius` ordena por distância/ID e trunca se `limit>0`. Faixa ordena por projeção. Suporte Cleric/Bard e a parte de escudo de Paladin percorrem aliados no raio, independentemente do `limit` ofensivo. |
| Duração, incidência e pulsos · float s, `hits` int | `HeroSkill.duration,interval,tick_interval,hits` alimentam clocks diferentes. `PersistentDamageAreas` rejeita duração ≤0 e intervalo ≤ epsilon, captura raio/duração/intervalo/dano/limite uma vez. | Pulso inicia após um intervalo, inclui a borda final e recupera pulsos atravessados por delta longo. Cada área reavalia alvos independentemente. Twin Strike usa `interval` entre golpes. Boss Druid usa `hits` e `interval` além do pulso coletivo do mundo. |
| Invocação · HP/ATK float, vida s, cap int | Somente Necromancer. Esqueleto recebe `HPmáxInvocador×magnitude` (0,40→0,50) e `ATK efetivo no cast×damage` (0,50→0,60), vida 12 s e até 2 por dono. | Herda snapshot na criação, sem nova aplicação automática das maestrias do invocador. Usa `HeroConfig` novo com ataque melee padrão, intervalo 1,5 s, MOVE 75, alcance 40, detecção 420; básico sem catálogo cai no dano melee direto. Pode receber buffs como aliado vivo. Morte do dono remove vinculados; expiração não rende recompensa de inimigo. |
| Inimigos e chefe · base int, HP corrente float | E11 horda 1: HP 2, ATK 1, 40 px/s, alcance 32 px, 1 s. Horda 2: 3, 1, 50, 32, 1,2 s. Boss: HP 20, ATK 2, 35, 48, 1,5 s. | `EnemyStats`, `LightweightEnemy`, grupo leve e `CombatBoss` consomem os perfis. Nenhuma fonte global de atributos do jogador modifica stats inimigos. Dano fracionário a comuns vai para `_hp: float`. |

## Buffs, efeitos condicionais e snapshots

- **Cleric e Bard** aplicam fontes distintas, respectivamente `blessing` no ATK e `anthem` no relógio do básico. Mesmo tipo de magnitude igual ou maior substitui/renova a entrada; um buff mais fraco não substitui o mais forte. `HeroSkills.advance_unit` expira registros e os consumidores passam a ler o valor sem buff. Não há reaplicação cumulativa por frame. A cura de Cleric ocorre em cada aplicação válida mesmo que a bênção não substitua a anterior.
- **Paladin** combina dano e escudo com a lógica acima. Um escudo mais fraco pode renovar o tempo do escudo ainda remanescente sem alterar seu valor nem autor. **Guardian** usa Heavy Swing no básico e Shield Bash no cone; os coeficientes observados não aplicam empurrão ou escudo próprio. A redução experimental de stagger é de heróis, sem fonte de redução global na torre.
- **Necromancer** captura ATK efetivo, incluindo bênção ativa, no spawn. Um escudo ou buff posteriormente aplicado ao esqueleto é efeito separado sobre o próprio alvo. A classificação do futuro resolver deve preservar essa distinção para evitar reaplicar uma mesma fonte na herança.
- **Druid** usa impacto 0,50×, raio 80 px, dois pulsos de 0,50× a cada 1 s e limite 8. Procura o agrupamento em alcance de lançamento, cria área fixa e aplica os hits de impacto. Grasp of Nature amplia para 92 px; Ancient Roots eleva cada pulso para 0,60×. O boss mantém pulsos próprios além da área. **Alchemist** usa impacto 0,75×, raio 70, oito alvos, cinco pulsos de 0,35×. Concentrated Acid usa 0,40× e Advanced Corrosion acrescenta o sexto pulso sem alterar impacto. Áreas sobrepostas executam independentemente. Comuns não recebem root, slow, vulnerabilidade ou dano periódico acoplado.
- **Momento de captura**. Cast com delay captura potência no início para ações de área persistente. Outras ações retardadas usam a potência da execução. Projéteis retêm a potência e velocidade do disparo; explosão consulta alvos no impacto. Twin Strike congela o dano do segundo golpe na preparação. Áreas guardam o dano por pulso com o snapshot recebido; o recurso da skill ainda acompanha a apresentação. Cooldown da skill é armado no cast válido, não no impacto.

## Equivalência, diferenças e decisões

| Classe de diferença | Exemplo verificado ou análise | Decisão para P02.2 |
| --- | --- | --- |
| Equivalência direta isolada | Knight Sword Mastery e Archer Rapid Fire dividem intervalo por 1,10. Knight mediu 1,5 → 1,363636 s. Torre mediu 2 → 1,818182 s (+10% de frequência). Multiplicar por 0,90 daria 1,35 s para Knight, cerca de 1% abaixo do intervalo atual. | Representar frequência e redução direta como operações distintas, incluindo deltas fixos em segundos. |
| Divergência matemática e balanceamento | Assassin Common com bônus de classe e Quick Hands mediu 1,239669 s (`1,5/1,10²`). Somar ambos como +20% produz 1,25 s, +0,83% no intervalo. Com Bard +25%, o intervalo estacionário legado derivado é 0,991736 s; aditivo +45% dá 1,034483 s, +4,31%. A fixture observou o relógio cair de 1,239669 para 1,114669 em 0,1 s. | Adaptar composição legada explicitamente; aprovar quando, se houver, unificar essas fontes com a soma nova. |
| Divergência matemática | Lancer com MOVE de classe, global e Swift Advance dá `(82,5+7,5)×1,10=99` px/s. Somando os três +10% sobre 75 resulta 97,5, cerca de −1,52%. Archer com global +10% e Swift Arrows +20% dá 422,4 vs 416 px/s (−1,52%). Mage Common com ATK +1 global, Arcane Knowledge +10% e bênção +15% dá 5,06 vs 5,00 ATK (−1,19%). São comparações matemáticas, sem nova regra em execução. | Preservar etapas legadas. Definir semântica por fonte, especialmente classe, global e buff. |
| Nomenclatura e escopo | `HERO_REACH` afeta alcance de carga/lançamento, cone e comprimento de faixa; `CIRCLE` segue raio, a largura não escala. `TOWER_SPEED_PERCENT` é frequência. O efeito `mastery_cdr` é delta em pontos percentuais da skill. | Fixar a terminologia. Não mapear raio, alcance, largura e detecção como um atributo genérico único. |
| Caps | Observado 25% combinado no runtime (Assassin 4 → 3,8 com maestria, 3,0 no cap a partir do teste de 80%). Redução experimental limitada a 25%, 0% por padrão. Drag tem piso 0,1 s no código; o catálogo termina em 3,8 s. Básico não aplica 0,20 s globalmente. Soul Bar inexiste nesta etapa. | Design propõe 50% Skill CDR, 60% redução, 30% capacidade Soul Bar, 2 s drag e 0,20 s básico. Tratar todos como futuro, preservando caps legados até aprovação e testes de fontes. |
| Precisão e apresentação | A fixture mediu perda de 0,45 HP com 1,1 de dano, 0,5 de escudo e redução de 25%; cura 0,30 deixou 0,15 faltante. Invocações de Necromancer mediram HP 3,6 → 4,5 e ATK 2,5 → 3. Corpo e posições usam tipos numéricos próprios; distâncias de teste exibem pequenas diferenças de precisão de vetor. `starting_hp_for` trunca HP exibido, `starting_attack_for` arredonda ATK, `RunResult.tower_hp` converte para int. Proxy E11 arredonda HP inicial com `ceili`, mas `receiver.take_damage` usa HP real para torre/heróis. `EnemyStats.max_hp/attack_damage` e ATK da torre são inteiros. | Deixar a simulação float nos atributos contínuos. Isolar apresentação e não alargar recurso inteiro de torre/comuns por acidente. Conferir a diferença de tratamento de HP residual (epsilon em `CombatHealth`, zero exato nos leves). |
| Regra de design futuro | Knight `(2+1)×(1+0,40+0,30+0,15)=5,55`; multiplicar por fonte daria 6,279. Meteor Shower `5×1,45=7,25`; raio `100×1,30=130`. Nível 5 `T×0,80` corresponde a +25% de frequência isolada, sem acrescentar esse +25% novamente. Cura produzida/recebida usa escopos separados. XP e redução de Soul Bar são exemplos de design, sem consumidores no runtime atual. | Usar como casos matemáticos do novo contrato, sem ativar cartas, níveis, relíquias ou Soul Bar. |

A matriz completa de efeitos distingue valores configurados de observações de combate. Os sete ajustes E10 não trazem de volta status negativos. As variantes legadas e a exceção do boss em Nature’s Grasp requerem adaptadores explícitos até eventual decisão de design.

## Riscos de regressão por composição

- `apply_tower` muta a mesma torre e repõe HP. Reaplicar no mesmo objeto repetiria bônus, dividiria novamente o intervalo e curaria. No fluxo atual a sessão aplica na preparação e o Lab usa recriação de arena. Preservar o momento, não reaplicar no tick.
- `apply_individual` muta loadout/cópia de ação. Chamá-lo duas vezes no mesmo objeto pode repetir ADD ou MULTIPLY. `effective_hero` espera valores de referência, e os setters do loadout reconstroem atributos quando classe/raridade mudam. O código normal filtra IDs únicos e materializa a ficha antes da ação. Evitar misturar referências, fichas resolvidas e ações mutáveis.
- `HeroConfig/HeroLoadout/HeroSkill` têm referência recíproca para dados e alcance; `HeroSkills/CombatHero/ArenaCombat` se conhecem por execução e sinais. Refatorar dependências no nível de entrada de dados, sem adicionar preload de cenas ao núcleo de atributos. Os dois consumidores de CDR (spawn e alteração no Lab) devem conservar clamp e carga proporcional.
- O Lab e a run compartilham efeitos, mas o Lab também força ações, pausa e modifica cadência. `_measure_mastery` usa um alvo e janela específicos; por exemplo, mede tempo restante do buff, alcance por HP perdido no anel adicional e ataque básico por valor gravado no relógio. Uma aprovação focal não prova comportamento em todo posicionamento ou DPS sustentado. Manter regressão de eventos de morte, coletas, projétil em voo e áreas simultâneas.
- A instrução antiga sobre sprites estáticos e desaparecimento visual imediato em `AGENTS.md` diverge do runtime E11/animações aprovado e da preservação desta etapa. Propor atualização documental específica em decisão autorizada, para explicitar o ciclo lógico e a representação visual distinta. Código e instrução permanecem preservados nesta auditoria.

## Reproduzir e comparar

O arquivo local `tests/fixtures/p02_1_attribute_baseline.json` é a cópia congelada. `tests/attribute_baseline.gd` emite `ATTRIBUTE_BASELINE_JSON=` com as propriedades resolvidas e o caso condicional. O objeto congelado acrescenta os hashes de entrada e os 56 pares de `MASTERY_FOCAL_OK` obtidos por `tests/hero_skills.gd`.

A partir da raiz do jogo, em um shell PowerShell descartável, isole o perfil antes de iniciar a Godot. Use limite de 30 s por processo. Feche o shell após os testes para descartar suas variáveis de ambiente.

```powershell
$studioDir = Resolve-Path (Get-Content .studio-path)
$godotPath = (Get-Content (Join-Path $studioDir 'config/tools.local.json') | ConvertFrom-Json).godot
$fixtureRoot = Join-Path ([IO.Path]::GetTempPath()) ('ashen-p021-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $fixtureRoot | Out-Null
$env:APPDATA = $fixtureRoot
$env:LOCALAPPDATA = $fixtureRoot
$env:XDG_DATA_HOME = $fixtureRoot
$env:XDG_CONFIG_HOME = $fixtureRoot
$env:XDG_CACHE_HOME = $fixtureRoot
& $godotPath --headless --path . --quit-after 240 --script res://tests/attribute_baseline.gd
& $godotPath --headless --path . --fixed-fps 60 --quit-after 6000 --script res://tests/hero_skills.gd
```

Comparar por classe/raridade, ID, escopo e campo. Dois processos deram a mesma captura estrutural. Comparar unidades e valores discretos exatamente. Para floats, tolerância absoluta de 0,0001 para HP, dano e clocks, e tolerância adequada ao subpixel, de 0,001 px nos deslocamentos medidos. Exigir o resultado do teste e ausência de erros de script; presença de um marcador isolado não basta.

| Grupo | Resultado observado |
| --- | --- |
| Fixture `attribute_baseline.gd` | Duas capturas idênticas de 14×4 fichas, 33 globais, 56 individuais, cinco globais de herói isoladas, todas as maestrias combinadas, torre isolada/combinação, CDR, 0,1 s de ação, escudo e cura. |
| `hero_skills.gd` | `GODOT_HERO_SKILLS_OK`, 14 linhas `SKILL_OK` × três raridades e 56 linhas `MASTERY_FOCAL_OK`. A primeira execução apontou referência obsoleta a `health` em um comum E11 no teste de recovery. Corrigida apenas a fixture para usar `take_damage/current_hp`. A repetição completou sem erro de script. |
| `mastery.gd` | `GODOT_MASTERY_OK`. Compras e legado em fixture isolada. |
| `combat.gd` e `progression.gd` | `GODOT_COMBAT_OK` e `GODOT_PROGRESSION_OK`. Seed 704 chegou a derrota em 30,93 s de simulação sem ultrapassar 30 s de relógio de execução. A execução preliminar com corte de 1.200 quadros terminou antes do marcador; a repetição usou limite de 6.000 quadros e 29 s de relógio. |
| `enemy_ai.gd` | `GODOT_ENEMY_AI_OK`. E11, colisões, isolamento e cenário real de maestria representativo. |

Pendências de validação para o próximo gate: todos os pares de fontes possíveis e tempos de aplicação no limite de um frame; equivalência dos 56 efeitos com um novo resolver; medição de cadência prolongada sob alternância de buffs; validação gráfica. Não foi executada bateria de pacing prolongada, benchmark, build ou exportação. Nenhum save real foi aberto ou usado como fixture.

## Proposta de implementação mínima para P02.2

Criar um resolver tipado sem nós e sem dependência de cena. Entrada imutável da classe, tier, raridade e referência da torre. Fontes são identificadas por ID estável e escopo, com operações explícitas para fixo, percentual de referência, percentual de frequência, redução percentual de intervalo, redução fixa em segundos e substituição de parâmetro. Ativar apenas fontes com consumidor. Cada construção resolve uma vez por ID válido e mantém ação básica e skill como descritores separados. Deixar status ativos e clocks com seus consumidores. Emitir uma ficha efetiva e um registro dos estágios em testes para explicar diferenças.

1. Implementar primeiro as funções puras e o adaptador legado, exercitando as tabelas e os casos de composição sem mudar a produção. Não introduzir novos caps no modo de equivalência.
2. Fazer a comparação saída a saída com a fixture e documentar cada diferença. Levar ao desenvolvedor decisões sobre aditividade que alteram cadência, estágio de MOVE/REACH e buffs, fator de captura, caps e limites de precisão. Separar as decisões de produto de discrepâncias de nomenclatura.
3. Deixar integração de `HeroLoadout`, `MasteryProgress`, torre, `HeroSkills` e Hero Lab para o gate da P02.3. Recalcular no spawn ou quando mudar fonte/contexto. Buffs são consultados ou atualizados quando muda o status, sem refazer catálogo no loop. Manter os mesmos snapshots de projétil e área. Usar um ponto por consumidor para alternar para o caminho legado durante a transição de testes, sem segundo combate. Rollback reverte a ligação do consumidor e mantém os mesmos dados, IDs e saves.

Aprovação necessária antes da P02.2. P02.1 entregou o inventário e baseline do checkout. Os casos de equivalência futura estão preparados, com as medições pós-resolver e o aceite manual ainda por realizar.

## Fontes oficiais consultadas

- [index.html](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/index.html) · `74a5d8fc89073e6f8e03cde893dbc2193e3ac1b1`
- [operational-development-plan.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md) · `4e56bbbf0577b45f9483a699cc7772c4967e52c2`
- [mastery-tree.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/mastery-tree.md) · `f28fc7c410190709aa2c5166e56baac2d767fbaa`
- [hero-soul-mastery.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-soul-mastery.md) · `6cd2708046faffea101e71c3128d44daeabefe7b`
- [hero-masteries.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-masteries.md) · `7cf6483c64a512f621d13a3e611287ed7570df28`
- [hero-progression.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-progression.md) · `7a526bc7835e8ad856dd9043e96a23a7be242b88`
- [hero-skills.html](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-skills.html) · `5b2fc90f352ce17bdd2a7fa5e620774d2c11a3dd`
- [hero-basic-attacks.html](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-basic-attacks.html) · `8ac9719e5d553717d243fd258006f42746d55f4f`
- [damage-area-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/damage-area-system.md) · `1ca31b40011d538df7f854be8f4a6458b0b5349f`
- [enemy-system-2.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-system-2.md) · `be9855e5184e8861bc7001ef64c887894ff5663c`
- [p00-auditoria-tecnica.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p00-auditoria-tecnica.md) · `455a23c0c11e776eee32d4dec858efcb0e98bcca`
- [p01-4-localizacao-validacao-integrada.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p01-4-localizacao-validacao-integrada.md) · `68863ab2e20f26797c3336782c80edf4e5060e51`

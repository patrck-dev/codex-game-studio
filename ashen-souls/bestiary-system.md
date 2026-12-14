# Ashen Souls — Bestiary & Monster Mastery 1.0

**12/12/2026 — Sistema aprovado pelo desenvolvedor; implementação e validação pendentes.** [Master GDD 0.28](index.html) · [Enemy Catalog](enemy-catalog.md) · [Lightweight Enemy System](enemy-system-2.md) · [Global Mastery Tree](mastery-tree.md) · [Galeria de referência](mobs/). O HTML de assets é referência de catálogo, não interface do jogo nem fonte de contadores reais.

## 1. Regras
Bestiary no Santuário, duas categorias Monsters (30 comuns) e Bosses (8 regulares + Demon Lord). Estado Undiscovered (0 mortes), Discovered (primeira morte), Mastered (marco de maestria atingido). Revelar ficha após primeira eliminação, mostrar silhueta/estado não descoberto antes. Um marco por espécie comum, inicialmente 5.000 eliminações, configurável por ID estável para calibrar diferenças de frequência. Total mínimo teórico 150.000 mortes de comuns, não meta obrigatória para concluir a jornada. Continuar contador após marco. Recompensa gratuita, automática, única, permanente, sem slots, nova moeda ou compra. Consolidar no encerramento normal inclusive derrota; aplicar efeitos somente na próxima run. Não alterar atributos de inimigos, frequência de spawns por poder do jogador, chances de cartas ou quantidade de Ashes por morte.

## 2. Catálogo de recompensas dos comuns
Distribuição aprovada: cinco espécies por atributo, 25 recompensas da torre e cinco dos heróis. O vínculo específico abaixo é uma proposta editorial inicial para playtest, pois o desenvolvedor aprovou as famílias e a distribuição, mas não escolheu cada par monstro/passiva. Não modificar IDs reais para corresponder a nomes exibidos; auditar mapeamento no runtime. Alterar distribuição somente com aprovação, preservando conquistas.

| Level | Monstro | Marco | Passiva | Efeito |
|---:|---|---:|---|---|
| 1 | Mushroom Monster | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 1 | Goblin Warrior | 5.000 | Tower Strength | +2% ATK da torre |
| 1 | Orc Warrior | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 2 | Goblin Archer | 5.000 | Tower Reach | +2% alcance da torre |
| 2 | Skeleton Warrior | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 2 | Werewolf | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 3 | Goblin Assassin | 5.000 | Tower Strength | +2% ATK da torre |
| 3 | Kobold Archer | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 3 | Bone Spider | 5.000 | Tower Reach | +2% alcance da torre |
| 4 | Goblin Mage | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 4 | Skeleton Dagger Thrower | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 4 | Spiked Toad | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 5 | Skeleton Crawler | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 5 | Skull Crab | 5.000 | Tower Reach | +2% alcance da torre |
| 5 | Cursed Scarecrow | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 6 | Skeleton Chain Whipper | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 6 | Coffin Slug | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 6 | Spectral Jellyfish | 5.000 | Tower Strength | +2% ATK da torre |
| 7 | Headless Warrior | 5.000 | Tower Reach | +2% alcance da torre |
| 7 | Branch Golem | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 7 | Plague Doctor | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 8 | Undead Hound | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 8 | Evil Treant | 5.000 | Tower Strength | +2% ATK da torre |
| 8 | Sorcerer | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 9 | Frost Wraith | 5.000 | Tower Resistance | +2 p.p. redução de dano recebido pela torre |
| 9 | Lantern Wraith | 5.000 | Hero Vitality | +1% HP máximo global dos heróis |
| 9 | Crystal Beast | 5.000 | Tower Vitality | +2% HP máximo da torre |
| 10 | Skeleton Butcher | 5.000 | Tower Strength | +2% ATK da torre |
| 10 | Purple Insect Demon | 5.000 | Tower Tempo | +2% frequência de ataque da torre |
| 10 | Skeletal Bishop | 5.000 | Tower Reach | +2% alcance da torre |

Totais isolados ao completar: +10% HP máximo da torre, +10% ATK da torre, +10% frequência de ataque da torre, +10% alcance da torre, +10 pontos percentuais de redução de dano recebido pela torre, +5% HP máximo global dos heróis. Somar percentuais de mesmo atributo no resolver central, respeitar caps e distinção frequência/intervalo. Não aplicar bônus de HP durante a run que desbloqueia. Efeitos pequenos por espécie não são garantia de equilíbrio conjunto; medir sinergias com maestrias, cartas e relíquias. Nenhum bônus altera ficha de monstro.

## 3. Chefes
Contabilizar derrotas por ID, revelar ficha na primeira morte válida, mostrar caveiras e habilidades conforme Boss System; Demon Lord aparece com apresentação especial. Referências de marco para futura maestria: 25 por Lesser Boss, 20 por Greater, 15 por Supreme, 10 para Demon Lord, por espécie. **Escopo inicial: somente histórico e descoberta dos chefes; passivas de chefes não especificadas, não conceder.** Não exibir promessa de recompensa não definida. Treasure Goblin é entidade especial de evento, não integra os 30 comuns nem os nove chefes; não criar maestria extra nesta versão.

## 4. Registro e persistência
Serviço centralizado (nome sugerido BestiaryService), sem _process/_physics_process, sem novo Node por inimigo. Usar evento de morte lógica existente, o mesmo ponto autorizado que dispara XP/drop; não esperar Ashen Fade, não contabilizar por absorção de Ashes, não contar hits, remoção, despawn, fuga ou morte duplicada. Identificar espécie por ID imutável de dados, independente de sprite/locale. Contar qualquer fonte legítima (herói, torre, carta, invocação), inclusive comuns de eventos e reforços permitidos de chefes; cada morte uma vez. Hero Lab e diagnóstico não alteram contadores ou conquistas reais.
Manter deltas por ID em memória durante run, por exemplo Dictionary[StringName,int] ou estrutura compatível com versão Godot; não armazenar log individual de mortes nem salvar a cada kill. 30 inteiros de 64 bits = 240 bytes de dados numéricos brutos, sem overhead de estrutura; 39 = 312 bytes. Incremento esperado O(1) em média, não medição. No encerramento, transação de progressão existente consolida deltas, verifica cruzamento do marco (>=, inclusive múltiplos hits), registra IDs de recompensa única, atualiza descoberta, salva contadores e unlocks atomicamente/idempotentemente. Não aplicar duas vezes ao reabrir resultados/recarregar. Salvar versão, totais e IDs de desbloqueio junto ao perfil, não criar save paralelo. Migração de perfis antigos inicia contadores em zero se não houver dados históricos confiáveis por espécie; não inventar histórico. Se dados antigos existirem, auditar e migrar sem duplicar. Crash/abandono seguem política geral a decidir na fundação; progresso não salvo pode ser perdido, sem prometer recuperação. Não disparar save específico por morte ou milestone. Aplicar snapshot de passivas no início da próxima preparação, via resolver existente, não inserir loops por frame. Não bloquear morte/drop/XP se UI estiver fechada.

## 5. Interface
Acesso Bestiary no Santuário, visual neutro, branco/cinza, laranja nas ações e seleção, consistente com [Sanctuary UX/UI](sanctuary-ux-ui.md). Abas Monsters/Bosses, lista/galeria filtrável por nível/caveiras, seleção abre ficha com sprite oficial, nome localizado, classificação, atributos fixos, tipo de ataque, habilidades de chefe quando descobertas, total de eliminações, barra e número atual/meta para comuns, descrição da passiva e estado adquirido. Contador continua acima do marco; barra satura. Indicar descoberta/maestria nova nos resultados e na aba, sem modal ou pausa no combate. Para chefes, apenas contagem/descoberta inicialmente. Não confundir com a Soul Bar, que não tem números. A UI lê snapshot de dados; não atualizar a cada morte durante combate. Layout definitivo a validar com designer. Não modificar a galeria web nem o protótipo de UI nesta revisão.

## 6. Aceite
Testes focados: mesma morte contabilizada uma vez com todas as fontes e AoE, tipos corretos, despawn não conta, comuns de eventos contam, chefe conta separadamente, 4.999→5.000 e múltiplas mortes no mesmo tick, vitória/derrota, commit repetido, recarga e migração, contador após maestria, aplicação aditiva somente na run seguinte, caps, ausência de recompensa de chefes e isolamento do Hero Lab (pode simular unlocks sem salvar). Perfil sem dados antigos inicializa corretamente. Teste de desempenho comparável com contagem ligada/desligada no combate completo E11; objetivo de 500 comuns simultâneos a 60 FPS ainda não medido, registrar hardware, cena, entidades e frame time. Sem alegar custo zero ou FPS garantido. Requisitos e recompensas configuráveis; calibrar por taxa real de eliminação/espécie. Não exigir grind de 150.000 para validar: usar perfil de teste isolado com limiares próximos.


## Referência de produção visual
[Permanent Progression — Visual Assets 1.0](permanent-progression-visual-assets.md): inventário dos assets recebidos e orientações de reutilização. Produção gráfica concluída; integração pendente. Não altera as regras deste documento.


## 7. P12 — Estratégia operacional autorizada (13/12/2026)

P11.3 e P11 aceitas funcionalmente pelo desenvolvedor, mantendo pendências visuais de World Events e Relics. P12 em uma entrega única, exclusivamente no perfil descartável, por reutilizar catálogo, registro de baixa/deltas P01, transação terminal P01/P09/P11, resolver P02/P09 e componentes do Santuário. Nenhuma produção/migração real. Referências: [P01.2](relatorios/p01-2-evento-baixa-logica-deltas.md), [P01.3](relatorios/p01-3-persistencia-transacional-migracao-teste.md), [Mastery Tree §§8–8.1](mastery-tree.md), [Enemy Catalog](enemy-catalog.md), [Sanctuary UX/UI](sanctuary-ux-ui.md), [protótipo](ui-demo/index.html) e [Permanent Progression Visual Assets](permanent-progression-visual-assets.md). Parâmetros novos de operação/organização abaixo são propostas para aceite ao enviar prompt, não balanceamento final.

### Contadores e maestria

Reutilizar RunProgress.record_kill, ArenaCombat.enemy_died e RunResult.species_kills ou equivalentes atuais do mesmo pipeline, nunca acrescentar um segundo consumidor que contabilize as mesmas mortes. 39 IDs oficiais (30 comuns, oito chefes regulares e Demon Lord), nomes/atributos do catálogo e fichas fixas; verificar vínculo editorial da tabela §2 aos IDs imutáveis do runtime sem renomear/recriar espécies. Demon Lord consta no catálogo/contador sem histórico inventado, habilidade ou combate provisório creditado; permanece não descoberto até baixa oficial disponível na P14. 30 marcos por espécie, padrão 5.000 configurável por ID; +2% torre HP/ATK/frequência/alcance, +2 p.p. redução de dano torre, +1% HP de herói, cinco espécies por família, conforme tabela §2. Apenas as 30 recompensas; chefes somente descoberta/contagem, sem marco exibido ou bônus. Treasure Goblin, altar, baú, portal, chefes provisórios e entidades fora do catálogo não contam; comuns legítimos de evento/reforços de chefe contam normalmente. Contabilizar uma vez por morte válida de RUN ativo, qualquer autoria; não por Ashen Fade, drop, coleta, hit, fuga, remoção ou despawn. Usar deduplicação existente, mapa de deltas por espécie, sem novos nós, process por frame, varreduras, log por kill, I/O ou atualização de UI por morte.

Consolidar totais e IDs de recompensa no mesmo candidato terminal P01 com recibo/ciclo/nonce e confirmação por leitura, inclusive derrota normal. Cruzamento >= marco, inclusive lotes e múltiplos marcos de espécies distintas; manter total acima do marco, recompensa única, nunca perder conquista por alteração posterior do limiar. Abandono/crash pré-terminal descarta deltas e conserva perfil anterior; recarga/retry/rollback pelo escritor existente, sem autosave durante combate. Ausência de histórico confiável = zero (sem inventar histórico, backfill por XP/recordes ou executar migração P09). Preservar contadores confiáveis existentes em perfis descartáveis; proposta de reconciliação inicial P12: se total já consolidado atingir marco e ainda não tiver ID de recompensa, conceder automaticamente em uma única transação do perfil isolado antes do primeiro snapshot de preparação, sem recalcular por frame, sem crédito de mortes ou moeda; falha mantém perfil válido e impede publicação de recompensa não confirmada. Não revogar direitos já concedidos. Respeitar validações e limites inteiros vigentes do schema, reportar incompatibilidades em vez de truncar, resetar ou alterar migração. Não acessar/ler/copiar/escrever saves reais.

### Passivas e integração

Gerar fontes únicas por espécie dominada; snapshot imutável de recompensas confirmadas antes da reencarnação, aplicado à torre e aos heróis recrutados presentes/futuros conforme escopo. Não aplicar recompensa desbloqueada na run em curso, nem equipar, gastar, conceder Ashes extras ou duplicar por recarga. Composição aditiva de novas fontes elegíveis no mesmo atributo/escopo com maestrias, relíquias e cartas, preservando referência legada e contrato P09.2; frequência não redução direta do intervalo, alcance da torre não raio de skill, redução de dano da torre separada dos heróis e cap vigente. Totais isolados +10% HP/ATK/frequência/alcance da torre, +10 p.p. redução de dano da torre, +5% HP máximo dos heróis. HP inicial cheio conforme máximo efetivo, sem cura de desbloqueio durante run; respeitar HP residual, escopos e herança existente de invocações. Hero Lab pode simular qualquer conjunto de unlocks em configuração diagnóstica isolada via mesmo resolver, sem persistir contadores, descobertas, conquistas, saldo ou alterações do loadout real. Não alterar E11/E08.1, fichas, XP, spawns, Ashes, cartas ou demais mecânicas. Não modificar baseline P02 nem alterar regra material silenciosamente.

### Interface e apresentação

O protótipo atual não possui tela Bestiary completa; estender a linguagem existente (carvão, cinza, serifas, ação/seleção laranja) sem alterar o HTML de referência. Reutilizar composição de Heroes/Relics: abas Monsters/Bosses, lista ou grade à esquerda com filtros nível/caveiras e scroll; ficha à direita com sprite oficial, nome/atributos/classificação e, para chefes, habilidades disponíveis. Antes da descoberta, silhueta/estado desconhecido sem revelar ficha, nome ou habilidade; após descoberta, total histórico e ficha; comuns mostram barra e número atual/meta, descrição da passiva e estado dominado com selo padrão estático quando disponível, barra saturada acima do marco. Chefes sem barra de maestria, meta futura, passiva ou selo de maestria; Demon Lord apresentação especial sem antecipar detalhes não definidos. Contadores de descoberta/maestria separados (comuns 30, chefes 9), se exibidos; sem botão de compra/equipar. Novidades nos resultados somente após commit confirmado e na aba, sem modal/pausa de combate. UI lê snapshot, nunca por kill. Usar assets oficiais disponíveis, referência da galeria mobs/ para catálogo, selo 32×32 de Permanent Progression se disponível; não presumir publicação de binários, usar fallback leve e listar ausências. EN/PT-BR fallback EN, 1280×720/1600×900, resize, foco/ESC/Voltar, contraste e navegação consistentes. Sem redesign geral ou antecipar P13.

### Gate de aceite e economia

Usar fixtures descartáveis próximas ao marco (4.999→5.000, lote acima, 30 recompensas sintéticas sem grind). Verificar contagem de todas as fontes e AoE, espécie/ID correto, duplicata, despawn, eventos/reforços, chefes oficiais vs provisórios, Lab isolado, derrota normal e caminho terminal de vitória existente sem declarar Demon Lord implementado, abandono/crash, retry/rollback/recarga, contagem contínua e recompensa única, reconciliação de histórico confiável vs ausente e snapshot na próxima run. Exercitar 30 IDs via tabela/fixtures e seis famílias de efeitos reais individualmente e em combinação, totais e caps com maestrias/relíquias/cartas, recrutas futuros e ausência de alteração da run de desbloqueio. Reusar testes P01/P09/P11 para infraestrutura, regressões somente diretamente afetadas; se mudança material de cálculo, parar integração afetada e reportar antes/depois. Teste focal comparável de custo de contagem no combate E11 (mesma cena/seed/composição/carga, com e sem contabilização apenas em diagnóstico, reutilizar harness/baseline se realmente comparável; registrar hardware, entidade/carga, duração e frame time; até 30 s por execução quando aplicável). Não criar toggle de produção, benchmark amplo ou prometer 500 comuns/60 FPS; se ambiente não suportar comparação, declarar não medido e reservar gate P14. Validar UI em execução quando possível, headless não prova visual. Sem build/export, auditoria repetida ou grind. Resumo no chat até 150 palavras, evidências, contagem de IDs/efeitos, custo medido ou pendente, assets, playtest. Sem relatório formal/publicação pelo Codex. Modelo Sol Médio Standard; escalar somente conflito material de persistência/matemática. P12 aguarda aceite posterior; P13 não autorizada.


## 8. P12 — Validação funcional (13/12/2026)

Conforme resumo do Codex, Bestiary com 39 entradas, 30 recompensas e seis famílias de bônus no playtest isolado; chefes apenas descoberta e histórico. Consolidação no encerramento normal inclusive derrota, aplicação na próxima preparação. Baixa única, marco 4.999→5.000, composição, rollback, recarga e isolamento Lab passaram conforme relato. Interface inspecionada em PT-BR 1280×720 e EN 1600×900, resize validado. Selo de maestria usa texto provisório; integração do asset oficial estático pendente. Playtest: tools/playtest_p04.gd -- --bestiary-fixture --locale=pt_BR, perfil descartável.

Desempenho focal relatado: i7-8700, 100 comuns E11, oito pares de amostras, mediana tick mais baixas em lote 5,94 ms sem contagem e 5,92 ms com contagem. Diferença −0,02 ms (aprox. −0,34%), invertida na segunda rodada (valores não fornecidos). Não há evidência de custo adicional consistente neste ensaio, nem comprovação de custo zero, melhoria, equivalência estatística ou 500 comuns/60 FPS. Manter teste completo de desempenho no gate P14; não repetir benchmark amplo agora. Parecer favorável ao aceite funcional com pendência visual, sem inspeção independente. Reutilizar evidências existentes para critérios não discriminados no resumo e verificar somente lacunas materiais. P12 aguarda aceite explícito, P13 não autorizada, migração real bloqueada.


## 9. P12 — Aceite funcional (13/12/2026)

O desenvolvedor aprovou funcionalmente a P12 no playtest isolado conforme resumo: 39 entradas, 30 recompensas, seis famílias, persistência, snapshot, composição e interface. Selo estático oficial permanece pendente; manter fallback textual até o arquivo oficial disponível e validar integração visual sem alterar mecânicas. Ensaio focal E11 com 100 comuns não indicou custo adicional consistente, sem comprovar custo zero, equivalência estatística ou 500 comuns/60 FPS; validação quantitativa completa permanece P14. P13.1 autorizada no ambiente isolado para consolidar a interface e assets disponíveis. Nenhuma migração real.


## P13.4 — Integração do selo oficial (13/12/2026)

Conforme resumo do Codex, selo oficial de maestria integrado e layout corrigido no playtest isolado, resolvendo a pendência gráfica registrada na P12/P13.1. Não inferir inspeção independente do asset/runtime nem alteração de regras ou recompensas. P13.4/P13 aguardam aceite explícito. Sem migração real.

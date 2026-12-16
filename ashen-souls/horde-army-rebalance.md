# Ashen Souls — Horde & Army Rebalance 1.0

**15/12/2026 · Refinamento pós-P14 · PLANEJADO.** Direção aprovada: mais ação, grandes hordas, exército gradual, heróis e torre mais resistentes; teto inicial de **150 inimigos comuns vivos simultaneamente**. Os demais números deste plano são hipóteses experimentais para playtest e aceite por etapa, não valores finais nem evidência de runtime. Não reabrir P00–P14. A capacidade técnica anteriormente medida (300 comuns + 10 heróis) é referência histórica, não meta de ocupação desta atualização.

## 1. Objetivo e restrições

Aumentar a frequência de ataques, mortes, recrutamentos e momentos de poder sem tornar o combate ilegível ou transformar inimigos em esponjas de dano. A dificuldade cresce por quantidade, composição e frequência de spawn; preservar atributos fixos por espécie, seleção elegível por Depth, cinco fases contínuas de 240 s, progressão e transições existentes. Não usar escalonamento automático por poder do jogador, ondas tradicionais ou reforços ordinários durante chefes. Preservar E11/E08.1, resolver central de atributos, cadências independentes, recovery de movimento de 0,5 s, ataques e skills de cada classe, invocações autorizadas, eventos, cartas, relíquias, localização, saves e fluxos UI. Sem novos sistemas, alterações de persistência, migração, build/exportação ou produção.

## 2. Curva experimental

| Depth | Comuns vivos (faixa observacional) | Heróis vivos (referência) |
|---|---:|---:|
| I | 10–30 | 1–5 |
| II | 25–55 | 4–8 |
| III | 40–85 | 7–12 |
| IV | 65–115 | 10–16 |
| V | 90–150 | 14–20 |

Faixas não são mínimos garantidos, nem caps rígidos por Depth. Uma equipe eficiente pode limpar a arena abaixo delas. Heróis não recebem recrutamento gratuito, garantido ou limite novo para atingir a tabela. Usar parâmetros de spawn existentes (intervalo, quantidade, orçamento de ameaça, composição e distribuição espacial), com pulsos suaves de pressão e alívio sem interromper hordas. O teto global é configurável e inicialmente 150; considerar toda entidade comum viva, inclusive reforços comuns de eventos e chefes, não apenas o director. Chefe principal e aliados não contam. Se o teto for atingido, não criar comuns adicionais, não apagar sobreviventes e não acumular dívida para rajadas futuras. Verificar capacidade/reservas no momento da criação para evitar overshoot por emissores simultâneos; respeitar a política existente de evento/chefe quando não houver vaga, sem alterar recompensas ou inventar retries. Não usar objetos mortos em Ashen Fade como contagem de vivos. Medir spawns, mortes/min, ocupação e taxa de reposição, não somente pico de ocupação.

## 3. HAR-01 — Survivability & Tower Power

Auditar valores-base efetivos e consumidores no Godot local (o repositório de documentação não é prova do runtime). Aplicar os valores abaixo como HP-base de nível 1 antes dos modificadores, pelos recursos de dados e resolver existentes; preservar precisão fracionária, buffs, cura e regras de level up, sem multiplicação duplicada. Os demais atributos de heróis e inimigos ficam intactos nesta etapa. Se o teto vigente de partida puder ultrapassar 150, aplicar a guarda global mínima já nesta etapa, sem aumentar o ritmo de spawn; completar a calibração em HAR-03.

| Tier | Classe | Max HP base experimental |
|---|---|---:|
| 1 | Knight | 25 |
| 1 | Archer | 12 |
| 1 | Mage | 12 |
| 1 | Assassin | 16 |
| 2 | Guardian | 40 |
| 2 | Barbarian | 30 |
| 2 | Cleric | 22 |
| 2 | Firemage | 20 |
| 2 | Bard | 22 |
| 3 | Paladin | 50 |
| 3 | Lancer | 35 |
| 3 | Druid | 32 |
| 3 | Necromancer | 25 |
| 3 | Alchemist | 25 |

Torre inicial: Max HP 120, ATK 3, intervalo básico 0,6 s (DPS teórico 5), alcance 220 px nas unidades do mundo vigentes. Preservar alvo, projétil, VFX, tiers ofensivos existentes e modificadores; não introduzir regeneração natural, novos ataques ou novas evoluções. Se cura/dano fixo existente perder relevância, registrar para revisão posterior, não alterar silenciosamente. Se configuração proposta conflitar com uma regra de runtime, expor diferença antes de expandir escopo. Aceite: valores e HUD corretos, dano/cadência/alcance reais e identidade de classes preservada, cura e level up coerentes, combate e derrota funcionais, perfil descartável, F5 disponível.

## 4. HAR-02 — Combat Intensity

Baseline vigente: frequência de básicos +25% (intervalo-base ×0,80, não ×0,75); preservar cooldown-base especial anterior à HAR-02 (×1,00). A redução experimental ×0,85 foi revogada pelo desenvolvedor em 16/12/2026; ver HAR-02.1 no registro de execução. Preservar independência ATK SPD/Skill CDR e modificadores de nível. Auditar gargalos de animação e limites de cadência; não alterar recovery para contorná-los. Para modalidades existentes, experimentar cleave e perfuração em 3–5 alvos, pequena AoE em 4–8 alvos como referência observacional; não impor caps novos nem converter single-target em AoE. Preservar parâmetros e formatos originais quando já adequados. Buscar comuns frágeis eliminados em 1–2 ataques quando compatível com o perfil; não rebalancear catálogo indiscriminadamente. Não aumentar ATK global ou enfraquecer inimigos antes de medir. Aceite: hits únicos, alcance/área reais coerentes, sem duplicação de dano, skills e básicos independentes, reposicionamento funcional; observar DPS e mortes/min.

## 5. HAR-03 — Horde Director

Ajustar o director existente às faixas da seção 2, mantendo início acessível e crescendo até Depth V. Configurar os parâmetros de quantidade/frequência/composição por Depth e subperíodo com os dados já existentes. Validar cap global 150 com múltiplos emissores, morte e nova vaga, saturação e entrada em Boss Phase. Spawns válidos sem sobreposição inválida; reforços próprios somente conforme especificação. Não usar IA adicional nem alterar HP/ATK de comuns por Depth. Evitar rajada de spawns após pausa/chefe. Aceite: contagem máxima ≤150, distribuição legível, progressão de pressão e respiro, sem overflow ou travamento. Registrar medidas com heróis, torre, VFX e invocações reais.

## 5.1. HAR-03.1 — Hero Movement & Tactical Repositioning (16/12/2026)

**Direção solicitada pelo desenvolvedor; implementação pendente.** Inserir entre HAR-03 e HAR-04, sem renumerar as sete etapas principais; subgate obrigatório da HAR-03 para avanço. Não presumir aceite da HAR-03 a partir desta solicitação. Esta decisão substitui a direção anterior de ausência de retorno obrigatório à região da torre: retorno agora é regional, nunca a um território individual ou ao centro da torre.

### A. Detecção e concentração do combate
- Reduzir raio de detecção individual de novos alvos; proposta inicial de teste: 65% do valor efetivo anterior por classe, respeitando alcance de ataque efetivo para não inutilizar ranged. Não alterar alcances, raios de dano, áreas, cadências ou aquisição de alvos aliados de suporte por consequência. Auditar valores existentes e expor ajustes por classe no Inspector.
- Dois raios adicionais globais configuráveis em unidades do mundo, centrados no ponto de chão da torre: raio de defesa médio-grande (R_def) e limite de perseguição automática maior (R_chase). Calibrar contra dimensões reais da arena, câmera/zoom e margem de spawn; R_chase deve permanecer afastado das bordas visíveis e dos locais de spawn. Não usar pixels de tela ou mudar regras com resolução; registrar valores escolhidos e referência da câmera. Nenhum território individual, formação forçada ou slot fixo. Diagnóstico opcional no Hero Lab, sem círculos na UI normal.
- Dentro de R_def, heróis sem alvo patrulham autonomamente, reutilizando a patrulha anterior; destinos e trajetos autônomos de patrulha permanecem dentro da região central, sem territórios individuais. Adquirir alvo inimigo apenas se dentro da detecção individual e da zona de engajamento R_chase; não buscar globalmente, inclusive chefes. Perseguir somente até R_chase, sem ultrapassá-lo por cadeia de alvos ou perseguir continuamente inimigos nas bordas. Ranged param ao alcançar distância de ataque; não alterar geometria do hit de skills já executadas. Se alvo morrer, ficar inválido, sair da zona ou exigir ultrapassar limite, retornar se fora de R_def. Retornar a ponto próximo logo dentro de R_def, não à torre nem necessariamente à posição original. Durante retorno fora de R_def não iniciar nova perseguição; ao entrar, retomar aquisição normal e patrulha quando sem alvo. Usar pequena margem/histerese configurável para evitar oscilação na borda. Movimento normal, sem teleporte por perseguição ou retorno. Reutilizar consultas, movimento e seleção existentes, sem buscas adicionais por frame nem mudanças em IA comum, E11 ou E08.1.
- Drop manual pode ficar fora de ambos os raios: respeitar a posição escolhida, sem clamp radial. Após soltar, respeitar a recuperação de locomoção vigente de 0,5 s quando aplicável e retornar autonomamente à região de defesa se estiver fora dela, sem perseguir inimigos periféricos. Não criar recovery adicional por drop nem bloquear ataques por recovery de locomoção. Não alterar bônus de movimento ou regras de cooldown de reposicionamento existentes (baseline global compartilhado de 5 s antes dos modificadores de Mastery Tree) sem autorização. A liberdade solicitada é espacial, não revogação do cooldown. Valores de raios são baseline experimental, não aprovados numericamente.

### B. Arrastar o herói real
- Ao iniciar um drag autorizado, retirar imediatamente a instância real da simulação de combate (estado temporário de drag, não morte/despawn), esconder corpo em campo e exibir seu sprite/representação seguindo o cursor, com feedback simples. Sem cópia combatendo no ponto original. Suspender locomoção, aquisição de alvo e novas ações; retirar da seleção de alvos de aliados/inimigos e da participação em colisões. Revalidar referências em hits atrasados; enquanto segurado, não recebe novos hits diretos/área nem novas curas/buffs diretos, não causa novos hits a partir de cast ainda não comprometido. Efeitos já efetivamente lançados, áreas e summons existentes seguem ciclo de vida original; não cancelar em massa, não duplicar nem disparar cast gratuito.
- Preservar instância, HP, nível, XP, identidade, buffs existentes e relógios sem reset; manter XP coletiva dos recrutados vivos como proposta, sem tratar drag como morte ou vaga de recrutamento. Durante drag, suspender carga de básico/skill (preservar carga proporcional), sem pausar a partida ou outros heróis; efeitos temporários existentes seguem suas regras de expiração em tempo ativo. Não permitir aproveitar o drag para limpar estados/recovery ou recarga. Após soltar, restaurar atuação/colisão conforme regra abaixo e preservar recovery de locomoção existente de 0,5 s quando aplicável, sem criar atraso adicional ou mudar os relógios de ataque. Um drag ativo por vez, sem timer artificial novo. Cancelamento/foco perdido/pausa/tela de cartas/fim da run/reset devem encerrar com segurança usando fluxo existente; nunca deixar herói invisível, intangível ou órfão. Se a run acabar, limpar sem reintroduzir entidade; cancelamento normal devolve ao ponto de origem sem reset ou benefício. Decisões de clocks, XP e elegibilidade são propostas operacionais para aceite.

### C. Drop livre, inclusive sobre inimigos e torre
- Aceitar qualquer ponto da área jogável, inclusive ocupado por heróis, inimigos, invocações ou torre e fora dos raios automáticos. Não rejeitar por ocupação, não procurar vaga distante, não snap para anel de defesa. Somente tratar limites físicos da arena/fora de área jogável; não confundir UI com chão. Resolver coordenadas pelo ponto de chão e transformação de câmera existentes.
- Se soltar sobre outro combatente, respeitar o ponto escolhido; resolver sobreposição local de forma leve e limitada apenas para o herói reposicionado, reutilizando colisão/movimento existentes. Se necessário, fase de separação temporária restrita aos pares sobrepostos, sem invulnerabilidade pós-drop, sem empurrar/teleportar a horda ou desativar colisão global. Restaurar colisão normal assim que livre; fallback local determinístico se ficar preso, sem loop infinito. Não exigir espaço livre para concluir o drop.
- Se soltar dentro da pegada física da torre, aceitar e retirar imediatamente o herói para o ponto externo mais próximo (ou movimento curto garantido para fora, sem depender de alvo, inclusive em arena vazia), usando geometria do corpo e margem mínima; centro exato usa direção determinística, por exemplo origem do drag. Resolver saída mesmo com inimigos ao redor; não ficar oculto dentro da torre. Esta é exceção ao ponto exato de drop e à espera de recovery para locomoção: não liberar ataques antecipadamente. Fora da pegada física da torre não deslocar por causa de sprite/oclusão visual. Não tornar a torre atravessável para inimigos.
- Preservar seleção/feedback/controles existentes, sem custo adicional ou restrição nova. Manter colisor de comuns e E08.1 intactos, não introduzir sistema de navegação, status ou separação global.

### D. Aceite e testes focais
Hero Lab e partida compartilham runtime. Testar em perfil isolado e janelas curtas: melee/ranged não detectam spawn periférico; patrulha ativa sem alvo dentro da defesa, perseguição limitada, retorno após morte/perda seguido de patrulha, sem oscilar ou concentrar no centro; drop fora dos raios aceito e retorno; arraste remove instância de combate e alvos, sem reset de clocks/HP ou duplicação, demais entidades continuam; drop em horda densa, aliados, torre inclusive centro e arena vazia; colisão restaurada, nenhum dano novo enquanto segurado e vulnerabilidade restaurada no drop; cancelamento/pausa/encerramento sem órfãos; recovery de locomoção de 0,5 s preservado, sem novo bloqueio de ações. Reutilizar cenário denso existente, sem benchmark amplo; confirmar ausência de regressão focal nos básicos/skills, sem repetir suítes. Reportar raios anteriores/novos, arquivos, política de drag/overlap, evidências e limitações; F5 e aceite manual do desenvolvedor. Não alterar HAR-01/02, director HAR-03, recrutamento, economia ou chefes. HAR-04 permanece bloqueada até aceite da HAR-03 e subgate HAR-03.1.

## 6. HAR-04 — Army Building

Baseline de pesos relativos de categorias (ordem: Active Offensive, Active Support, Passive Hero, Passive Tower, Hero Recruitment, Soul Contract): 25 / 15 / 20 / 10 / 15 / 15. Soma 100; não são chances de obter uma carta em oferta. Preservar três IDs distintos e normalização por slot, elegibilidade, tiers condicionais existentes, bônus contextuais de cura e contratos de chefes. Manter duplicatas, nível 1/XP 0 no recrutamento, sem XP retroativa. Multiplicadores experimentais comuns a Hero Recruitment e Soul Contract:

| Heróis vivos recrutados (sem summons) | Multiplicador |
|---|---:|
| 0 | 5× |
| 1 | 4× |
| 2 | 3× |
| 3–5 | 2× |
| 6–10 | 1,5× |
| 11–15 | 1× |
| 16+ | 0,75× |

Os pesos iguais de Recruitment e Contract são proposta experimental que modifica a preferência-base anterior pelo contrato; se o teste mostrar perda de variedade ou excesso de recrutamento, ajustar antes do aceite. Não mudar preços/estoque da loja nem garantir recrutamento em oferta. Testar distribuição e fronteiras, contagem de vivos, ausência de duplicação de recompensas e recuperação após perdas. Acompanhar crescimento real do exército por Depth e escolhas por categoria; a faixa de 14–20 no final é ambição, não garantia (pode conflitar com 15–25 escolhas totais e escolhas passivas/ofensivas). Revisar HAR-04/HAR-05 em conjunto se evidências indicarem incompatibilidade.

## 7. HAR-05 — Progression & Economy

Manter 1 Ashes por comum e 1 XP coletiva base por comum/10 por chefe. Medir antes de mudar. Soul Bar atual 10/+5; baseline experimental 15/+8 somente se frequência de cartas ficar excessiva. XP acumulada atual 0/15/40/75/120; experimentar 0/40/100/200/350 se nível 5 chegar cedo demais. Preservar excedentes, fila, pausa, recompensas únicas, modificadores, cura de level up, despertar e créditos coletivos. Meta inicial 15–25 escolhas por run; avaliar também distribuição temporal, pausas/min e possibilidade real de recrutar e melhorar heróis. Não forçar spawns para obter escolhas. Revisar cura fixa de cartas/heróis e danos fixos contra novo HP somente com evidência e aceite. Medir Ashes/run e velocidade de aquisição da Mastery Tree/Bestiary; nenhum custo permanente alterado neste update sem autorização separada. Aceite: progressão não instantânea, recompensa frequente sem fragmentar combate, heróis recém-recrutados continuam úteis, sem perda/duplicação de recursos ou alteração de saves.

## 8. HAR-06 — Boss Rebalance

Somente após o poder médio da equipe ser observado. Comparar duração dos confrontos e capacidade de reação com as referências do Boss System, perdas, HP da torre e DPS real. Ajustar parâmetros fixos por chefe se necessário, sem escala dinâmica por quantidade de heróis, sem novas skills ou hordas ordinárias. Preservar regras de chegada, reforços autorizados, recompensas e encerramento. Não estipular HP novo antes dos dados. Aceite: chefes não evaporam no início do confronto, tampouco viram esponjas; builds fortes podem vencê-los rapidamente.

## 9. HAR-07 — Validação e gates

Em F5, observar início com poucos heróis, desenvolvimento intermediário, final com exército, perda de equipe e recuperação, transição/chefe, derrota/vitória. Usar perfis descartáveis isolados e diagnósticos existentes; registrar hardware/resolução, FPS médio e P95/frame time, ocupação máxima, tamanho máximo do exército e summons, mortes/min e total, cartas e XP/níveis por Depth, HP/dano/perdas e duração de chefes, travamentos/cleanup. Meta de fluidez 60 FPS em combate completo com até 150 comuns; não declarar aprovação apenas por média de FPS ou compilação. Não repetir benchmarks extensos anteriores; testes técnicos focais ≤30 s por execução quando aplicável, partida manual do desenvolvedor como gate. Reutilizar evidências e validar a carga aliada ampliada, não presumir que benchmark 300+10 comprova 150+20+summons. Documentar alterações, resultados, pendências e rollback de parâmetros. Aguardar aprovação explícita a cada etapa. Estado inicial de HAR-01 a HAR-07: PLANEJADO. Sem avanço automático.

## Referências

- [Plano Operacional](operational-development-plan.md)
- [Master GDD](index.html)
- [Run Progression](run-progression.md), [Enemy Catalog](enemy-catalog.md), [Lightweight Enemy System](enemy-system-2.md)
- [Hero Progression](hero-progression.md), [Basic Attacks](hero-basic-attacks.html), [Hero Skills](hero-skills.html)
- [Soul Bar e cartas](roguelike-cards.md), [Boss System](boss-system.md), [Mastery Tree](mastery-tree.md)
- [Relatórios do Codex](relatorios/)

## Prompt inicial para Codex

Implementar somente HAR-01 do Horde & Army Rebalance 1.0 conforme este documento. Consultar o Plano Operacional e os arquivos de runtime relevantes; conferir o baseline real dos 14 heróis e torre e usar as tabelas experimentais de HAR-01. Alterar dados-base/configuração no resolver existente; expor parâmetros editáveis na Godot conforme arquitetura atual. Preservar fórmulas, bônus, cura, skills, VFX, UI, saves e trabalho local. Se o teto de comuns vigente superar 150, aplicar apenas a guarda mínima descrita na seção 3, sem alterar ritmo de hordas. Disponibilizar diretamente pelo F5 (partida e Hero Lab com lógica compartilhada). Fazer testes focais curtos com perfil descartável; não executar playtest longo, benchmark extenso, migração, build/export ou alterações de economia. Reportar valores antes/depois, arquivos, evidências e pendências, instruções de verificação manual e rollback. Aguardar aceite explícito antes de HAR-02.

## Registro de execução — HAR-01 (16/12/2026)

**Estado: IMPLEMENTADO · TESTADO TECNICAMENTE (parcial) · ACEITE PENDENTE.** Conforme relatório do Codex fornecido pelo desenvolvedor, disponível na main local pelo F5. Os 14 HP-base e os quatro parâmetros da torre coincidem com a tabela experimental HAR-01. Torre: DPS teórico 0,5 → 5,0. Dados de heróis e cena de torre compartilhados com Hero Lab; HP-base editável nos recursos e resolvido pelo adapter existente. Guarda Common Enemy Limit 150 em arena_combat/lightweight_enemy_group, abrangendo reforços e liberando vaga na morte lógica. Cadência e limites de jornada 16–24 comuns por Depth preservados. Alterados data/heroes, hero_config.gd, legacy_attribute_adapter.gd, tower.tscn, arena_combat.gd, lightweight_enemy_group.gd e expectativas b02_b.gd/global_mastery.gd/session.gd.

Validações relatadas em perfil descartável: GODOT_SMOKE_OK, relíquias/paridade Lab, HP das 14 classes em três variantes de raridade legada (não autoriza nova variante de classe), alcance/cadência/destruição da torre e bloqueio/reabertura de vaga usando teto reduzido. Maestrias globais: verificações da torre passaram; suíte geral ainda falha em Meteor e cura. Não há evidência de validação em saturação real de 150, que permanece em HAR-03/HAR-07. Nenhuma inspeção independente do runtime local realizada nesta conversa.

Gate pendente: diagnosticar asserções de Meteor/cura, distinguir expectativas antigas de regressões reais; corrigir somente defeitos comprovados atribuíveis à HAR-01 ou expectativas demonstradamente obsoletas, sem alterar efeitos aprovados ou mascarar falhas. Registrar falhas preexistentes comprovadas e dependências de updates de cartas. Verificar manualmente F5 (HUD, resistência, torre, derrota) em perfil isolado. Efeitos fixos potencialmente desproporcionais serão reavaliados com dados, sem rebalanceamento antecipado. HAR-02 a HAR-07 continuam PLANEJADOS; sem avanço antes de aceite explícito.

### HAR-01 — Encerramento das pendências técnicas (16/12/2026)

**Estado vigente: IMPLEMENTADO · TESTADO TECNICAMENTE · ACEITE MANUAL PENDENTE.** Segundo relatório do Codex fornecido pelo desenvolvedor, as sete falhas de Meteor e cura foram reproduzidas com os valores-base anteriores à HAR-01, identificadas como expectativas obsoletas e resolvidas exclusivamente em tests/global_mastery.gd (linha 93). Meteor: alvo no primeiro ponto sorteado e dano no frame de impacto; Tower Restoration: 30% de cura-base com bônus de maestria; Divine Healing: primeiro pulso após 1 s, cura de 10% do HP máximo com bônus de maestria; Sacred Ground: cura completa imediata. Nenhum efeito de combate nem valor-base HAR-01 alterado nesta correção. Teste em perfil descartável: GODOT_GLOBAL_MASTERY_OK 39/39 7955. Evidência relatada, sem inspeção independente do runtime. Pendências das sete asserções encerradas; não repetir testes já aprovados sem motivo. Validação manual F5 de HUD, torre, sobrevivência e derrota ainda pendente; saturação real de 150 permanece nos gates HAR-03/HAR-07. HAR-02 aguarda aceite explícito de HAR-01; demais etapas seguem planejadas.

### HAR-01 — Aceite de avanço e autorização HAR-02 (16/12/2026)

Desenvolvedor autorizou prosseguir após apresentação da validação técnica concluída e checklist manual. HAR-01 aceita para avanço (1/7 etapas); não houve relato explícito da execução de cada item manual, portanto não registrar evidência de playtest inexistente. HAR-02 autorizada para implementação, ainda PLANEJADA, conforme seção 4: frequência básica +25% (intervalo-base ×0,80), cooldown especial ×0,85, ajustes focais de capacidade de atingir múltiplos alvos apenas nas modalidades já existentes, preservando identidade, resolver, VFX, recovery de movimento 0,5 s, regras de área/hit, E11/E08.1 e valores HAR-01. Manter director, ritmo e limites por Depth atuais; cap global 150 preservado. Sem alteração antecipada de recrutamento, XP, economia ou chefes. F5, Hero Lab compartilhado, testes focais isolados e relatório; HAR-03 depende de novo aceite. Pendência de evidência manual HAR-01 pode ser observada junto ao próximo gate, sem repetir suíte técnica.

### HAR-02 — Implementação e validação técnica (16/12/2026)

**Estado: IMPLEMENTADO · TESTADO TECNICAMENTE · ACEITE MANUAL PENDENTE.** Conforme relatório do Codex fornecido pelo desenvolvedor, disponível na main local pelo F5; Hero Lab e partidas compartilham recursos editáveis no Inspector. Intervalos-base dos básicos ×0,80 e cooldowns-base especiais ×0,85 nas 14 classes, antes de modificadores; bônus de frequência próprios de Assassin e Druid preservados.

| Classe | Básico antes → depois (s) | Especial antes → depois (s) |
|---|---|---|
| Knight | 1,50 → 1,20 | 5,00 → 4,25 |
| Archer | 1,50 → 1,20 | 5,00 → 4,25 |
| Mage | 2,00 → 1,60 | 6,00 → 5,10 |
| Assassin | 1,50 → 1,20 | 4,00 → 3,40 |
| Guardian | 1,50 → 1,20 | 6,00 → 5,10 |
| Barbarian | 1,50 → 1,20 | 6,00 → 5,10 |
| Cleric | 2,00 → 1,60 | 5,00 → 4,25 |
| Firemage | 2,00 → 1,60 | 6,00 → 5,10 |
| Bard | 2,00 → 1,60 | 8,00 → 6,80 |
| Paladin | 1,50 → 1,20 | 6,00 → 5,10 |
| Lancer | 1,50 → 1,20 | 5,00 → 4,25 |
| Druid | 2,00 → 1,60 | 6,00 → 5,10 |
| Necromancer | 2,00 → 1,60 | 5,00 → 4,25 |
| Alchemist | 2,00 → 1,60 | 7,00 → 5,95 |

Limites de alvos dos básicos existentes: Paladin/Lancer 2→3; Cleric/Firemage/Druid/Alchemist 3→4 (Firemage inclui alvo principal). Bard preservado em 2, ou 3 com maestria. Raios, larguras, formatos e modalidades preservados. Ampliação de limites existentes, sem nova política de caps. Valores HAR-01 e ritmo atual das hordas preservados.

Teste focal em perfil descartável (tests/hero_skills.gd, linha 145): GODOT_HAR02_OK. Relatadas medições de cadência real das 14 classes, dano acumulado, hits, emissão de VFX de básicos, seis limites ampliados, independência ATK SPD/Skill CDR, recovery 0,5 s e reposicionamento preservando relógios; abertura de partida pelo fluxo normal. Sem inspeção independente do runtime. Não repetir suíte sem motivo. Aceite visual pendente (F5 → Hero Lab → F6, agrupar alvos e conferir golpes/VFX nas novas cadências). HAR-03 aguarda autorização explícita. Progresso: 2/7 implementadas, 1/7 aceita para avanço.

### HAR-02.1 — Restaurar cooldown-base das skills (16/12/2026)

**Decisão vigente do desenvolvedor:** revogar exclusivamente a redução de 15% dos cooldowns-base especiais da HAR-02, para preservar peso e valor das skills e espaço de progressão por Skill CDR. Restaurar os valores anteriores à HAR-02 (usar a coluna antes do registro de implementação): Knight 5 s; Archer 5 s; Mage 6 s; Assassin 4 s; Guardian 6 s; Barbarian 6 s; Cleric 5 s; Firemage 6 s; Bard 8 s; Paladin 6 s; Lancer 5 s; Druid 6 s; Necromancer 5 s; Alchemist 7 s. Preservar básicos ×0,80, limites ampliados de alvos, modificadores próprios de classe, independência ATK SPD/Skill CDR, recovery 0,5 s, HAR-01 e hordas atuais. Não reduzir bônus de Skill CDR nem mudar fórmulas, dano, VFX ou modalidades. Ajustar somente recursos e expectativas de testes diretamente afetadas. Validar valores-base e aplicação de Skill CDR com teste focal em perfil isolado, F5 disponível, sem repetir suítes completas. A tabela anterior permanece evidência histórica da primeira entrega HAR-02, não especificação vigente. Estado: correção autorizada, implementação e aceite pendentes; HAR-03 permanece bloqueada até novo aceite. Não presumir alteração no runtime a partir desta documentação.

### HAR-02.1 — Implementação e validação da correção (16/12/2026)

**Estado vigente da HAR-02: IMPLEMENTADA · TESTADA TECNICAMENTE · ACEITE PENDENTE.** Segundo relatório do Codex fornecido pelo desenvolvedor, correção disponível na main local pelo F5. Restaurados os cooldowns-base originais nas 14 classes: 4 s Assassin; 5 s Knight, Archer, Cleric, Lancer, Necromancer; 6 s Mage, Guardian, Barbarian, Firemage, Paladin, Druid; 7 s Alchemist; 8 s Bard. Alterados apenas os 14 recursos skill.tres e expectativas correspondentes em tests/hero_skills.gd (linha 147). Preservados básicos ×0,80, limites de alvos ampliados, maestrias, recovery 0,5 s e HAR-01. Teste focal em perfil descartável: GODOT_HAR021_CDR_OK; conferidos 14 valores-base, aplicação de Skill CDR, teto vigente de 25%, carga proporcional e relógio independente do básico. Evidência relatada, sem inspeção independente do runtime. Não introduzir novo teto de Skill CDR nem repetir testes aprovados sem necessidade. HAR-03 aguarda aceite/autorização explícita do desenvolvedor; validação visual permanece sem evidência relatada. Progresso: 2/7 implementadas, 1/7 aceita para avanço.

### HAR-02 — Aceite e autorização HAR-03 (16/12/2026)

**HAR-02 APROVADA expressamente pelo desenvolvedor em 16/12/2026**, incluindo a correção HAR-02.1. Evidências técnicas: GODOT_HAR02_OK e GODOT_HAR021_CDR_OK, conforme registros anteriores; não presumir evidência visual adicional não relatada. Baseline vigente: frequência de básicos +25%, seis limites de alvos ampliados, cooldowns-base especiais originais, teto vigente de Skill CDR 25%, recovery 0,5 s e HAR-01 preservados. Progresso: 2/7 etapas aceitas (28,6%).

**HAR-03 autorizada para implementação, ainda PLANEJADA.** Ajustar exclusivamente o Enemy Director existente conforme seções 2 e 5. Faixas observacionais de comuns vivos por Depth I–V: 10–30 / 25–55 / 40–85 / 65–115 / 90–150; teto global configurável de 150 comuns vivos de todas as origens, guarda HAR-01 preservada. Não tratar faixas como mínimos garantidos nem perseguir ocupação por reposição artificial baseada em poder do jogador. Ajustar dados existentes de intervalos, quantidade por emissão, orçamento de ameaça, composição elegível e distribuição espacial; introdução gradual e pulsos de pressão/alívio em tempo ativo, sem ondas com pausas. Preservar 240 s por Horde Phase, regras de eventos/chefes, atributos fixos por espécie, E11/E08.1, cadências e HP aprovados. Sem spawns ordinários durante chefes ou transições, sem dívida de spawn, sem remoção de sobreviventes. Validar guarda compartilhada com reforços, saturação de 150, liberação na morte lógica, ausência de overflow e retomada normal; usar diagnósticos existentes, perfil descartável e testes focais curtos. Disponibilizar F5 e reportar parâmetros antes/depois, medições efetivamente obtidas e pendências de playtest; não inferir pacing real por teste acelerado. Não alterar recrutamento, Soul Bar, XP, economia ou chefes; HAR-04 depende de aceite explícito. Sem novos sistemas, benchmarks extensos, migração, build/exportação ou produção.

### HAR-03 — Implementação e validação técnica (16/12/2026)

**Estado: IMPLEMENTADA · TESTADA TECNICAMENTE · ACEITE PENDENTE.** Conforme relatório do Codex fornecido pelo desenvolvedor, disponível na main local pelo F5. Director com grupos crescentes por Depth, curva compartilhada de pressão/alívio ao longo de 240 s (multiplicador de intervalo 0,78–1,10), lado inicial sorteado a cada emissão e rotação entre lados configurados. Tamanho de grupo é máximo por emissão, condicionado por orçamento, rota válida e vagas.

| Depth | Intervalo-base antes → novo (início–fim, s) | Grupo antes → novo | Orçamento antes → novo |
|---|---|---|---|
| I | 6,00–4,75 → 5,00–3,40 | 1–2 → 1–3 | 1–4 → 1–6 |
| II | 6,00–4,75 → 4,00–2,65 | 1–2 → 2–5 | 3–7 → 6–16 |
| III | 6,00–4,75 → 3,25–2,15 | 1–2 → 3–6 | 5–10 → 12–30 |
| IV | 6,00–4,75 → 2,75–1,70 | 1–2 → 4–8 | 7–13 → 22–49 |
| V | 6,00–4,75 → 2,25–1,35 | 1–2 → 5–10 | 9–16 → 36–77 |

Pesos finais de composição (secundárias / novas nível baixo / novas nível alto) 1:2:6 → 3:4:3; elegibilidade e atributos fixos por espécie preservados. Limites antigos 16–24 substituídos por guarda compartilhada de 150 comuns vivos de todas as origens, inclusive reforços. HAR-01, HAR-02 e HAR-02.1 preservadas.

Teste focal GODOT_HAR03_OK em perfil descartável: duas janelas de 8 s simulados por Depth, partindo de arena vazia aos 0 s e 201,6 s, com heróis, torre, VFX e invocações ativos.

| Depth | Spawns início / pressão | Mortes sob pressão | Pico vivo sob pressão |
|---|---|---|---|
| I | 1 / 6 | 0 | 6 |
| II | 4 / 15 | 1 | 15 |
| III | 6 / 22 | 1 | 21 |
| IV | 8 / 34 | 1 | 34 |
| V | 13 / 46 | 0 | 46 |

Teste de saturação atingiu 150, bloqueou novos comuns pelos caminhos de eventos e chefes e confirmou liberação na morte lógica. Após 12 vagas abertas, emissão seguinte repôs 8 no horário previsto. Passaram verificações de spawn fora da câmera, ausência de sobreposição na emissão e ausência de hordas ordinárias durante chefe e transição. Perfis e curva em data/journey; teto em Arena → Combat → Common Enemy Limit (arena_combat.gd:34); carregamento em journey_presentation.gd:31; orçamento e rotação em journey_depth.gd; teste em tests/enemy_director.gd:112.

Evidências relatadas, sem inspeção independente do runtime. As janelas confirmam progressão de emissão, não ocupação sustentada, dificuldade, taxa de mortes em partida natural ou FPS. Não extrapolar as amostras para uma run completa; monitorar concentração espacial, pressão de inimigos remanescentes na entrada de chefe, mortes/min, recrutamentos, cartas/pausas e níveis por Depth. Peso maior de espécies secundárias e novas de nível baixo é coerente com hordas numerosas, mas requer avaliação de variedade e dificuldade. Playtest manual F5 → Santuário → arena → Batalhar, F2 entradas e F3 FPS, preferencialmente em perfil isolado. Sem novos ajustes ou repetição de testes aprovados sem evidência. HAR-04 aguarda aceite explícito; progresso 3/7 implementadas, 2/7 aprovadas.

### HAR-03.1 — Inclusão de subgate de movimentação (16/12/2026)

Solicitação do desenvolvedor: reduzir detecção, concentrar combate na região da torre com retorno regional após perseguição, arrastar o herói real para fora do combate temporariamente e aceitar drop em qualquer ponto jogável, inclusive ocupado ou na torre com saída imediata. Especificação na seção 5.1. HAR-03.1 PLANEJADA, antes de HAR-04; mantém numeração e contagem de sete etapas principais. HAR-03 permanece tecnicamente validada, aceite não presumido. Sem alterações de runtime nesta documentação.

### HAR-03.1 — Entrega e revisão da patrulha

Conforme relatório do Codex apresentado pelo desenvolvedor, HAR-03.1 implementada na main local, disponível pelo F5. Detecção 420 → 273 u de base, piso no alcance ofensivo efetivo; defesa 260 u (antes patrulha até 260 e retorno a 169, primeira entrega espera dentro de 260 e retorno a 254); perseguição 700 → 315 u, independente do drop. Drop livre em toda área jogável, incluindo ocupações; mesma instância suspensa enquanto arrastada, colisões/novos danos/relógios suspensos, XP coletiva preservada, demais combatentes ativos. Sobreposição local e saída imediata da torre. Cooldown global de reposicionamento 5 s antes dos modificadores e recovery de movimento 0,5 s preservados. GODOT_REPOSITION_OK em perfil descartável: perseguição/retorno, básico interrompido antes do hit, ranged dentro do alcance, drop em horda densa, saída da torre, colisões, cancelamento por pausa/encerramento e pausa no Lab. Arquivos relatados: hero_config.gd, arena_combat.gd, hero.gd, hero_drag.gd, hero_skills.gd, hero_progression.gd, soul_card_targeting.gd, world_event_director.gd, hero_lab.gd, skill_visuals.gd e tests/reposition.gd. Sem inspeção independente do runtime; playtest sob pressão sustentada pendente.

**Correção solicitada pelo desenvolvedor — HAR-03.1 (patrulha):** a espera estacionária sem alvo não corresponde à intenção. Restaurar exclusivamente a patrulha autônoma anterior, restringindo destinos e deslocamentos de patrulha à região de defesa de 260 u. Preservar detecção 273 u com piso vigente, perseguição máxima 315 u, retorno a 254 u, drop livre e suspensão real de combate durante drag. Ao perder/eliminar alvo dentro da defesa, voltar à patrulha quando sem alvo; fora da defesa, retornar primeiro e então patrulhar. Após drop externo, retornar conforme regra vigente. Não patrulhar durante drag, ataque/cast, hit ou recovery que bloqueie movimento. Reutilizar lógica anterior de patrulha, respeitar colisões e evitar torre/centro, sem novos sistemas, consultas por frame ou mudanças em cadências, cooldowns e demais parâmetros. Teste focal: arena sem inimigos, patrulha efetiva dentro do raio, interrupção por alvo, retomada após baixa/retorno e drop externo; preservar recovery e arraste. F5 e relatório curto. Estado: primeira entrega tecnicamente testada, correção de design pendente; HAR-03 e HAR-03.1 sem aceite explícito, HAR-04 bloqueada. Não presumir que a correção já foi implementada.

### HAR-03.1 — Patrulha restaurada e diagnóstico F6 (16/12/2026)

Conforme relatório do Codex fornecido pelo desenvolvedor, patrulha autônoma restaurada pelo F5, dentro dos 260 u; interrupção por aquisição de alvo, retomada após baixa/perda e retorno a 254 u quando necessário. Detecção 273 u, perseguição 315 u, arraste real, drop livre, cadências, recovery e cooldowns preservados. GODOT_PATROL_OK em perfil descartável: movimento e destinos dentro do raio, interrupção por combate, retomada após baixa e retorno. Evidência relatada, sem inspeção independente do runtime. Correção de patrulha tecnicamente validada; aceite geral pendente.

Solicitação adicional de visualização: reutilizar overlay diagnóstico F6 existente, mostrando claramente no Hero Lab e na arena de partida quando disponível o círculo global do Defense Radius (260 u) centrado no ponto de chão da torre, com contorno verde, preenchimento discreto opcional e rótulo do valor efetivo; Max Chase Radius (315 u) em laranja tracejado como referência adicional, sem confundir com detecção individual. Manter demais diagnósticos existentes; detecção individual somente para herói selecionado se já suportada. Ler parâmetros efetivos do Arena Combat/Inspector, sem hardcode, atualizar com alterações em runtime se suportadas, usar coordenadas de mundo e escala/zoom reais; sem colisões, influência no combate ou desenho quando F6 desativado, sem nós/consultas por inimigo. Não alterar raios nem comportamento. Verificação visual F5/F6, sem repetir testes de patrulha. Estado da visualização específica: solicitada, implementação/verificação pendente; confirmar se já existente e ajustar somente se necessário. HAR-04 aguarda aceite explícito.

### HAR-03.1 — Região de defesa elíptica (16/12/2026)

Desenvolvedor apresentou dois prints: overlay F6 atual circular e região desejada em vermelho, elíptica horizontal, centrada na base da torre. Revisão de design: substituir os limites circulares globais de patrulha/defesa, retorno e perseguição automática por elipses concêntricas, com semieixos X/Y configuráveis em coordenadas de mundo, mantendo detecção individual e alcances ofensivos intactos. Referência visual aproximada do print desejado: 72% da largura e 83% da altura da imagem, sem depender da resolução para a lógica. Baseline experimental sugerida, em coordenadas projetadas equivalentes às unidades do mundo da primeira captura: defesa X 510/Y 295 u; perseguição X 535/Y 310 u; adaptar valores ao sistema de projeção real antes de aplicar (não achatar duas vezes). Margem de retorno interna proporcional ou equivalente à vigente, garantindo retorno a ponto próximo dentro da defesa. Valores não aprovados numericamente; calibrar pelo F6 e informar semieixos efetivos no Inspector. Esta revisão prevalece sobre as referências circulares anteriores de 260/254/315 u quando implementada.

Usar a mesma métrica elíptica no teste de posição, destinos de patrulha, limite de perseguição, retorno e desenho F6. Preservar patrulha restaurada, detecção 273 u com piso vigente, regras de combate, arraste real, drop livre inclusive externo, saída da torre, colisões, cadências, recovery e cooldown de reposicionamento. Retorno pela fronteira interna próxima, sem teleportar. F6: contorno da defesa com preenchimento discreto, perseguição externa tracejada; geometria e rótulos a partir dos parâmetros efetivos, câmera/zoom coerentes. Cor vermelha do print é referência de demarcação espacial, não obrigação de cor em produção. Teste focal de inclusão/exclusão em eixos X/Y e diagonais, patrulha e retorno; verificar visualmente sem repetir suítes. Estado: ajuste solicitado, ainda não implementado nesta conversa; HAR-03.1 aguarda aceite, HAR-04 bloqueada.

### HAR-03.1 — Redução da região elíptica (16/12/2026)

O desenvolvedor apresentou nova captura de referência (1374 × 689), reduzindo a elipse de defesa para aproximadamente 59% da largura e 70% da altura da imagem, considerando a detecção individual dos heróis. Esta referência visual substitui a anterior de 72%/83%. Baseline experimental sugerida: semieixos de defesa X 420/Y 250 u e perseguição X 450/Y 265 u, sujeitos à conversão pela projeção real e ajuste visual pelo F6, sem aplicar dupla compressão. Números não medidos no runtime nem aprovados como definitivos. Preservar detecção-base 273 u com piso vigente, alcance ofensivo, patrulha, retorno regional, drag e drop livre. A detecção não deve autorizar perseguição automática além da zona externa; manter margem de retorno interna. Sem alterar demais parâmetros ou avançar HAR-04. Ajuste de geometria ainda pendente de confirmação pelo Codex.

### HAR-03.1 — Implementação da geometria elíptica

**Estado: IMPLEMENTADA · TESTADA TECNICAMENTE · ACEITE VISUAL PENDENTE.** Segundo relatório do Codex apresentado pelo desenvolvedor, disponível pelo F5. Patrulha, retorno e perseguição utilizam elipses centradas no ponto de chão da torre; defesa semieixos X 420/Y 250 u, perseguição X 450/Y 265 u, margem interna de retorno 6 u em cada semieixo (414/244 u). Detecção-base 273 u preservada; aquisição automática respeita a elipse externa. Quatro semieixos editáveis em Arena → Combat, F6 exibe valores efetivos no Hero Lab e partidas. Em câmera de referência 1280×720 a 1×, defesa ocupa 65,6% da largura e 69,4% da altura; portanto a largura não coincide com a referência visual aproximada de 59% solicitada anteriormente. Para atingir 59% nessa câmera, semieixo X ≈378 u, conforme relatório. Opção de calibração visual sugerida, não autorizada nem implementada: defesa X 380/Y 250 e perseguição X 410/Y 265, preservando margem horizontal de 30 u; não aplicar sem decisão do desenvolvedor. Teste focal em perfil descartável aprovado, cobrindo patrulha/perseguição diagonais, retorno, drop e redesenho F6 no Hero Lab. Evidência relatada, sem inspeção independente do runtime. Não repetir testes já aprovados sem necessidade. HAR-03 e HAR-03.1 aguardam aceite explícito; HAR-04 permanece bloqueada.

### HAR-03 e HAR-03.1 — Aceite e autorização HAR-04 (16/12/2026)

**HAR-03 e HAR-03.1 aprovadas para avanço pelo desenvolvedor em 16/12/2026**, após confirmação visual da região elíptica em partida pelo F6. Manter os valores efetivamente implementados e exibidos na captura: defesa X 420/Y 250 u, perseguição X 450/Y 265 u, margem interna de retorno 6 u e detecção-base 273 u com piso vigente. A sugestão posterior de X 380/410 u não foi adotada. Preservar patrulha central, arraste real, drop livre, saída da torre e cooldown/recovery vigentes. Evidências técnicas anteriores registradas; a captura não comprova desempenho sustentado com 150 comuns nem balanceamento de jornada completa, que permanecem para validação integrada. Progresso: 3/7 etapas principais aprovadas (42,9%), incluindo o subgate HAR-03.1.

**HAR-04 autorizada para implementação**, conforme seção 6. Pesos-base relativos experimentais: Active Offensive 25, Active Support 15, Passive Hero 20, Passive Tower 10, Hero Recruitment 15, Soul Contract 15 (soma 100). Multiplicadores contextuais de Hero Recruitment e Soul Contract por heróis recrutados vivos, excluindo invocações: 0 → 5×; 1 → 4×; 2 → 3×; 3–5 → 2×; 6–10 → 1,5×; 11–15 → 1×; 16+ → 0,75×. Herói temporariamente arrastado continua vivo para a contagem. Preservar três IDs distintos por oferta, normalização por slot, elegibilidade, pesos internos de tier, efeitos contextuais de cura e contratos de chefes. Sem recrutamento garantido, alterações de catálogo, preços/estoque, novos caps de heróis, Soul Bar, XP, economia, chefes ou director. Testes focais em perfil descartável de fronteiras, normalização, distribuição e recrutamento único; F5 e relatório. Referências de crescimento do exército por Depth são observacionais; validar relação com escolhas na HAR-05. HAR-05 depende de novo aceite explícito.

### HAR-04 — Implementação e validação técnica (16/12/2026)

**Estado: IMPLEMENTADA · TESTADA TECNICAMENTE · ACEITE PENDENTE.** Conforme relatório do Codex apresentado pelo desenvolvedor, disponível na main local pelo F5. Pesos-base relativos das seis categorias na ordem prevista: 25/15/20/10/15/15 (soma 100); multiplicadores de Hero Recruitment e Soul Contract por recrutados vivos: 0 → 5×; 1 → 4×; 2 → 3×; 3–5 → 2×; 6–10 → 1,5×; 11–15 → 1×; 16+ → 0,75×. Parâmetros centralizados em data/cards/offer_balance.tres, editável no Inspector. Heróis arrastados contabilizados; invocações excluídas. Normalização por slot, tiers, modificadores de cura e regras de recompensa preservados.

GODOT_HAR04_OK em perfil descartável: fronteiras, três IDs elegíveis distintos por oferta, recrutamento duplicado no nível 1/XP zero e resgate único da escolha e do baú. Amostra de 256 ofertas por cenário (768 cartas): com 1 herói, 246 Hero Recruitment + 258 Soul Contract = 504/768 (65,625% dos slots); com 16 heróis, 113 + 108 = 221/768 (28,776% dos slots). Houve ofertas sem ambas as categorias nos dois cenários. Frações observadas de slots, não probabilidades de oferta com pelo menos uma opção nem escolhas reais do jogador. Evidência relatada, sem inspeção independente do runtime. Não repetir testes aprovados sem necessidade. Crescimento do exército, perdas, escolhas efetivas, frequência de cartas, ritmo de XP e Ashes/run ainda dependem de playtest; tratar em HAR-05/HAR-07 sem alterar economia permanente antecipadamente. HAR-05 aguarda aceite explícito. Progresso: 4/7 implementadas, 3/7 aprovadas (incluindo subgate HAR-03.1).

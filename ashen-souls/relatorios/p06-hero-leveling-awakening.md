# P06 — Hero Leveling e Soul Awakening

## Implementação

- `ArenaCombat` usa o evento de baixa lógica deduplicado da P01. `HeroProgression` credita +1 XP por comum e +10 pelo chefe, incluindo o provisório, a todo herói vivo. Fonte de dano, distância e papel do herói não afetam o crédito. Invocações não evoluem. Novos recrutas entram no nível 1 com XP zero.
- XP fracionária por instância, limiares acumulados de 15/40/75/120 e nível máximo 5. Um crédito pode atravessar vários limiares. Transições conservam instâncias e progresso. Ao evoluir, o herói recupera o HP inteiro, com os relógios, o recovery e a vulnerabilidade existentes.
- O primeiro nível 5 de uma classe cria um delta de despertar na run, mesmo quando duas instâncias evoluem juntas. O terminal elegível grava IDs de classe, Cinzas e ciclo do perfil descartável na mesma transação. Derrota e morte posterior do herói preservam o delta. Abandono e interrupção antes do terminal descartam o delta. O encerramento provisório da Depth V continua sendo fim de teste. Despertar não concede Almas de Herói e não habilita novas compras nesta etapa.
- O playtest mostra nível, tooltip de XP, aura enquanto o herói de nível 5 está vivo em combate, aviso de despertar, registro no resultado e estado da classe na aba **Heróis**. No Hero Lab, **Nível de diagnóstico → Aplicar ao herói selecionado** usa a mesma lógica de XP e o mesmo resolver em memória. Reiniciar a arena restaura nível 1.

## Composição provisória do resolver

A referência é a ficha P04 permanente já resolvida com classe, tier e maestrias. `LegacyAttributeAdapter.resolve_hero_level` aplica os fatores lineares uma vez à referência. Para `n = nível − 1`, HP máximo e ATK usam `1 + 0,10n`, MOVE SPD usa `1 + 0,05n` e o intervalo básico usa `1 − 0,05n`. A cadência de patrulha continua sendo o parâmetro separado do comportamento existente.

Blessing multiplica o ATK já ajustado pelo nível. Anthem continua avançando somente o relógio básico: intervalo nominal `intervalo permanente × (1 − 0,05n) / (1 + Anthem)`. A evolução conserva o tempo restante das recargas em andamento. Ataques seguintes usam o intervalo ajustado. Skill CDR, recovery, alcance e limites existentes mantêm sua composição.

A verificação anterior à integração confirmou igualdade exata no nível 1. No Assassin com maestria de cadência, o intervalo permanente de 1,239669 s corresponde a 0,793388 s no nível 5 com Anthem de 25%. Os testes de runtime também verificaram a expiração dos buffs e os relógios independentes. A fórmula é provisória para o diagnóstico. A normalização híbrida de produção segue pendente.

## Assets

A documentação oficial registra Level Up, Level 5 Aura, Soul Awakening e Reincarnation como recebidos, com integração binária pendente. A busca no runtime local não encontrou os quatro spritesheets. A implementação usa um anel e um pulso provisórios desenhados em código, sem recriação de PNGs nem alteração das animações aprovadas. Integração artística, pivôs e timings dos spritesheets ficam pendentes.

Referências. [Hero Progression](../hero-progression.md) · [Mastery Tree, seção 8.1](../mastery-tree.md#81-transição-do-resolver--decisão-aprovada-na-p021-12122026) · [Assets oficiais de progressão](../hero-progression-visual-assets.md) · [Plano Operacional](../operational-development-plan.md).

## Evidências

- `GODOT_HERO_PROGRESSION_OK` cobriu suporte, duplicatas, invocações, recém-recrutado, repetição de notificações de baixa, chefe e torre no mesmo passo em ambas as ordens, XP fracionária, múltiplos limiares, crescimento linear, cura, relógios, isolamento do Lab e recarga do despertar em derrota após morte do herói.
- `GODOT_P06_VISUAL_OK` confirmou em PT-BR nível 5, tooltip, aura, aviso sem pausa, abandono sem crédito e Heróis após encerrar em derrota. Essa verificação acelerou o progresso na fixture para inspecionar os estados.
- Passaram o smoke e as regressões focadas de Attribute Resolver, skills, animações, jornada, contratos, Soul Bar e persistência terminal da P01. Perfis descartáveis, limite de 29 s por execução. Nenhuma suíte ampla ou benchmark sustentado nesta etapa.

## Playtest

Use o procedimento PowerShell do [relatório P04](p04-soul-contracts.md), com a mesma raiz descartável e `res://tools/playtest_p04.gd -- --locale=pt_BR` ou `--locale=en`. Reserve um herói, prepare e clique em **Batalhar**. Passe o cursor sobre o indicador de nível para ver XP. Para conferir rapidamente a cura e a aura, abra o **Hero Lab**, selecione um herói vivo e aplique os níveis desejados. Após um despertar no playtest da jornada, conclua a partida normalmente e consulte **Heróis**. Repita com abandono para conferir a ausência de crédito.

Curva e densidade continuam sujeitas a playtest. Os saves reais e o fluxo convencional permanecem no caminho legado. A P06 aguarda aprovação.

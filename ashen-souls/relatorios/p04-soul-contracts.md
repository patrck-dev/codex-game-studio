# P04 — Soul Contracts e recrutamento

## Entrega

`tools/playtest_p04.gd` abre uma loja EN/PT-BR em perfil descartável. Reutiliza os slots e o tema da loja existente e entra na ArenaCombat com a jornada e o HUD da P03. O fluxo é selecionar oferta → confirmar compra → preparar → conferir os heróis → **Batalhar**. A loja não revela classes. Voltar da preparação mantém a reserva e o resultado já resolvido.

- **Loja:** Common/Rare/Epic custam 3/5/7 moedas e entregam exatamente um herói T1/T2/T3. Início em 5/5 moedas e duas ofertas Common. Reserves I–VII elevam a capacidade até 20 e somam apenas o delta ao saldo. Os oito desbloqueios preservam a sequência legada e fecham em 4 Common, 4 Rare e 2 Epic. Cada slot pode ser comprado uma vez por ciclo. Somente o encerramento da jornada renova o estoque.
- **Recrutamento:** `SoulRecruitment` filtra pelo tier antes do sorteio. Todos os pesos começam em 1 e são ajustáveis por classe em `class_weights`; os antigos bônus de chance ficam fora desse cálculo. O loadout passa pelo Attribute Resolver e pelas maestrias compatíveis. O sentinela interno `LEGACY` do resolver indica ausência de bônus individual para os contratos novos; o perfil novo guarda somente o ID de classe. Duplicatas recebem instâncias e IDs de combate independentes. A entrada `recruit` para futuros produtores valida posição e usa o mesmo resolver sem acessar a loja, saldo ou desbloqueios.
- **Persistência:** `SoulContractProfile` guarda o esquema de teste `p04-contracts-1` sob `user://p04-contract-fixtures`, dentro de uma raiz que o launcher exige ser descartável. Reusa o temporário, backup, validação e rename de `ProgressSave`. Saldo, slots em ordem, seed, estado RNG, classes preparadas, maestrias e histórico são gravados juntos. Uma resposta de escrita ambígua é resolvida conferindo o snapshot em disco. Uma sessão cujo snapshot já foi substituído não confirma a escrita. A conclusão usa o número do ciclo para evitar renovação repetida. Interromper uma jornada antes do encerramento restaura as reservas preparadas para recomeçar na Depth I.
- **Limites vigentes:** a UI exige ao menos uma reserva, como o fluxo legado. Preços e estoque atuais financiam até cinco unidades simultâneas, atendidas pelos cinco marcadores da arena. Isso é uma condição do diagnóstico. A P04 não define a capacidade futura nem o comportamento de uma partida sem heróis.

## Compatibilidade e decisões pendentes

O fluxo legado mantém seus saves v2/v3, compras, saldos, ordem das reservas, `seed`/`draw_state`, `drawn`/`opened`/`rarities`, coleção e maestrias. O esquema da P04 recusa abrir um documento de sessão legada. Uma fixture v3 com reserva revelada, reserva paga sem resultado, histórico e bônus de chance foi reaberta pelo leitor legado e permaneceu idêntica no disco.

Para a migração futura, o mapeamento P00 propõe preservar a classe, raridade, revelação e posição de reservas já resolvidas e consumi-las com o adaptador legado. O registro por variante fica como histórico. Reservas pagas sem resultado continuam sob o fluxo legado até decidir o tratamento do RNG e dos direitos associados. Os IDs das compras de chance ficam preservados e não têm efeito no sorteio novo. A política de migração e restituição requer decisão e evidência do preço original. Nenhum refund, save v4 de produção, conversão de saldo ou nova Mastery Tree foi ativado.

O fallback de corrupção alcança o último backup íntegro. Se o arquivo principal que continha uma preparação for destruído e o backup for anterior àquela escrita, os resultados ausentes não são recuperáveis pelo backup. Use uma instância por raiz descartável.

Fontes. [Soul Contracts](../soul-contracts.md) · [Sanctuary UX/UI](../sanctuary-ux-ui.md) · [Plano Operacional](../operational-development-plan.md) · [Auditoria P00](p00-auditoria-tecnica.md).

## Validação

- `GODOT_SOUL_CONTRACTS_OK` em Godot 4.7.2. Verificou 240 sorteios, as 14 classes, tiers, ausência de bônus individual, 5/5 moedas e estoque 4/4/2, compras únicas, reversão por falha, confirmação após retorno ambíguo, retomada exata do RNG, recuperação de backup, encerramento único, posições, duplicatas e recrutamento sem custo.
- `GODOT_P04_VISUAL_OK` no fluxo gráfico PT-BR. Verificou seleção sem débito, confirmação, navegação sem renovar estoque, preparação antes de Batalhar, spawn na Depth I e retorno à loja após a derrota.
- A suíte padrão `tools/validate.py --timeout 29 --test-input` passou nas 25 etapas, incluindo `GODOT_SMOKE_OK`, B04, Santuário e jornada P03. Attribute Resolver e localização passaram em execuções focadas. A regressão de persistência P01 passou com `--p01-3-test` exclusivamente na fixture descartável.

## Playtest

Na raiz do projeto, em uma sessão PowerShell dedicada:

```powershell
$studio = Resolve-Path (Get-Content .studio-path)
$godot = (Get-Content (Join-Path $studio 'config/tools.local.json') | ConvertFrom-Json).godot
$fixtureRoot = Join-Path ([IO.Path]::GetTempPath()) ('ashen-p04-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $fixtureRoot | Out-Null
$env:ASHEN_FIXTURE_ROOT = $fixtureRoot
$env:APPDATA = $fixtureRoot
$env:LOCALAPPDATA = $fixtureRoot
$env:XDG_DATA_HOME = $fixtureRoot
$env:XDG_CONFIG_HOME = $fixtureRoot
$env:XDG_CACHE_HOME = $fixtureRoot
& $godot --path . --script res://tools/playtest_p04.gd -- --locale=pt_BR
```

Reabra com a mesma raiz para conferir a retomada. Passe `--locale=en` para inglês. Acrescente `--stock-fixture` para abrir outro perfil com 1.000 pontos de maestria de teste e inspecionar os desbloqueios sem conceder recursos na jornada.

P04 aguarda aprovação. P05 permanece pendente.

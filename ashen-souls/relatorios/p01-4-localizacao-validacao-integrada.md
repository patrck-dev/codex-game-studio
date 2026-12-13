# Ashen Souls · P01.4 — Fundação de localização e validação integrada

**Implementada, testada tecnicamente e inspecionada em 1280 × 720.** A fundação P01 aguarda aceite do desenvolvedor. A P02 continua pendente de autorização.

## Auditoria e entrega

O checkout tinha texto inglês e português embutido em cenas, scripts e recursos, incluindo ofertas, maestrias, habilidades, configurações e mensagens de sessão. Não havia seletor ou preferência de locale. O progresso usava JSON v3 e o display usava um `ConfigFile` separado. `HeroCodex`, o cartão de recrutamento e os resultados exibiam o ID de classe capitalizado. Os temas atuais usam Cinzel e Alegreya. A cobertura desta entrega foi limitada a Settings, navegação representativa, resultado, contagem de reservas, avisos de gravação e nomes dos 14 heróis em apresentações já existentes.

| Arquivo | Alteração |
| --- | --- |
| `project.godot`, `locale/en.po`, `locale/pt_BR.po` | Registro nativo das traduções e fallback `en`. Os catálogos contêm 67 mensagens, incluindo a entrada plural de reserva. |
| `scripts/settings/settings_manager.gd` | `supported_locale`, `current_locale`, `select_locale` e `locale_changed`. A escolha é feita em inglês (`en`) ou português brasileiro (`pt_BR`), aceitando o código documentado `pt-BR` na normalização. O padrão em perfil sem idioma é inglês. O valor fica em `[language] locale` no `ashen-souls-settings.cfg`, com display preservado. |
| `scenes/ui/settings_screen.tscn`, `scripts/ui/settings_screen.gd` | Seletor discreto e tradução de rótulos, modos de janela, avisos e confirmação. A troca atualiza os consumidores sem recriar a partida. |
| `scenes/session.tscn`, `scenes/ui/run_overlay.tscn`, `scenes/ui/iron_shop.tscn`, `scripts/ui/iron_shop.gd`, `scripts/session/session_screen.gd`, `scripts/session/game_session.gd` | Navegação, plural de reservas, textos dinâmicos de preparação e resultado e avisos de gravação. O comportamento da sessão e os escritores de progresso continuam os mesmos. |
| `scripts/combat/hero_config.gd`, `scripts/session/pack_card.gd`, `scripts/ui/hero_codex.gd` | `HeroConfig.name_key()` deriva a chave de apresentação estável, como `HERO_KNIGHT_NAME`, sem alterar o ID `knight`. |
| `tests/localization.gd`, `tools/playtest_v4.gd` | Teste de localização e recarga. Launcher de perfil v4 descartável com checagem explícita do diretório isolado. |
| `docs/TASKS.md`, `docs/CONTEXT.md`, `docs/P01_FOUNDATION.md` | Checklist P01, aceite E11, atualização da referência da cena legada, convenções de localização e procedimentos. A regra estática antiga de `AGENTS.md` contrasta com o runtime animado já aceito. Ficou registrada como pendência documental para alinhamento, sem mudança de comportamento. |

## Convenção, fallback e expansão

Use `DOMÍNIO_ASSUNTO` para interface e estados e `DOMÍNIO_<ID>_NAME` ou `_DESCRIPTION` para conteúdo. Por exemplo, `UI_BATTLE`, `RESULT_VICTORY` e `HERO_KNIGHT_NAME`. Cadastre chaves em inglês e português. Controles com texto estático usam o próprio mecanismo de tradução da Godot. Textos dinâmicos usam `tr()` com `String.format()`, mantendo placeholders nomeados como `{level}` e `{points}`. Para contagens, use `tr_n()` e defina formas no catálogo gettext. Chave ausente no idioma atual usa inglês. Chave ausente em ambos mantém a própria chave, visível para diagnóstico.

Na P13, expandir de `en` e `pt-BR` para `es-ES`, `es-419`, `fr`, `zh-Hans`, `zh-Hant`, `de`, `ru`, `it`, `pl` e `tr`. Confirmar os códigos normalizados da Godot, especialmente as variantes de espanhol e chinês. Ativar cada idioma após revisar conteúdo, plural, placeholders e expansão do layout. Validar glifos e fallbacks de fontes licenciadas para latim, cirílico e CJK. As fontes e o filtro Smooth atuais permanecem. [TranslationServer](https://docs.godotengine.org/en/stable/classes/class_translationserver.html) · [Gettext na Godot](https://docs.godotengine.org/en/stable/tutorials/i18n/localization_using_gettext.html)

## Matriz de validação

| Critérios | Evidência |
| --- | --- |
| 1–4 · Catálogos, seleção e recarga | `GODOT_LOCALIZATION_OK` verificou os dois catálogos e acionou o seletor real. `GODOT_LOCALE_RELOAD_OK` confirmou `pt_BR` em um novo processo com o mesmo perfil temporário. Configuração de modo e resolução preservada. |
| 5–8 · Fallback, locale desconhecido, chave ausente, placeholders e plural | Teste inseriu uma mensagem apenas inglesa em memória e verificou seu uso no locale português. Locale desconhecido caiu em `en`. Chave ausente retornou o próprio identificador. O teste conferiu resumo de resultados com o nível real e plural de duas reservas. |
| 9–10 · Acentos e layout | Checagem de cobertura de glifos e inspeção de capturas reais de Settings em inglês e português e resultados em português, a 1280 × 720. Sem clipping ou sobreposição visível nessas capturas. Outros tamanhos, estados e idiomas não tiveram inspeção visual de localização. |
| 11–12 · Identidade, catálogo e contextos | A troca manteve o ID do recruta e o arquivo de progresso idênticos. Contagem de 40 espécies no catálogo. `GODOT_ENEMY_AI_OK` confirmou pool E11, contextos, chefe provisório, isolamento e colisões/E08.1. |
| 13–14 · Baixa única, deltas e resultados | `GODOT_PROGRESSION_OK` confirmou duplicatas, área, despawn, snapshots de vitória/derrota e precedência da derrota simultânea. |
| 15–16 · v4 experimental e v3 normal | `GODOT_TERMINAL_SAVE_OK` confirmou nonce, recibo, candidato, retry, backup e migração sintética v2/v3. A fixture de localização gravou o formato normal v3, mesmo após trocar o idioma. |
| 17–20 · Lab, economia, E11 e isolamento | `GODOT_ENEMY_AI_OK`, `GODOT_CRYSTALS_OK` e `GODOT_SANCTUARY_OK`. Importação limpa e `GODOT_SMOKE_OK`. `GODOT_DISPLAY_SETTINGS_OK` em headless e gráfico, sem carga de benchmark. Configurações e progresso só foram acessados em raízes temporárias. |
| 21–22 · Procedimentos reproduzíveis | Launcher v4 executado e caminhos impressos sob a raiz isolada. Playtest e benchmark documentados abaixo. O benchmark e o ciclo completo manual do v4 não foram executados nesta etapa. |

Godot 4.7.2, limite de 29 s por processo. A primeira execução do teste de localização apontou um argumento incompatível na checagem de fonte. O teste foi corrigido para passar o código Unicode esperado e reexecutado. Verificações técnicas posteriores concluídas. Sem build, exportação, benchmark longo ou acesso a save real.

## Playtest manual do v4 descartável

Na raiz do projeto, abra uma sessão PowerShell que possa ser fechada após o teste. Os caminhos de configuração e progresso ficam contidos no novo diretório temporário. O launcher usa a mesma cena inicial e recusa um `user://` fora de `ASHEN_FIXTURE_ROOT`. Reinicie com o mesmo diretório e ID para testar recarga. Um ID diferente cria outro perfil.

```powershell
$studioDir = Resolve-Path (Get-Content .studio-path)
$godotPath = (Get-Content (Join-Path $studioDir 'config/tools.local.json') | ConvertFrom-Json).godot
$fixtureRoot = Join-Path ([IO.Path]::GetTempPath()) ('ashen-p01-' + [guid]::NewGuid().ToString('N'))
New-Item -ItemType Directory -Path $fixtureRoot | Out-Null
$fixtureId = [guid]::NewGuid().ToString('N')
$env:ASHEN_FIXTURE_ROOT = $fixtureRoot
$env:APPDATA = $fixtureRoot
$env:LOCALAPPDATA = $fixtureRoot
$env:XDG_DATA_HOME = $fixtureRoot
$env:XDG_CONFIG_HOME = $fixtureRoot
$env:XDG_CACHE_HOME = $fixtureRoot
& $godotPath --path . --script res://tools/playtest_v4.gd -- --p01-3-test "--fixture-id=$fixtureId"
```

O console mostra o caminho exato de `profile.json` e das configurações. Confira que ambos começam com `$fixtureRoot`. Abra Settings, troque o idioma, reserve um pacote, complete a preparação e inicie uma partida. Deixe a torre cair para conferir o crédito terminal, feche o jogo e execute novamente a última linha. Verifique o idioma, saldo e loja do próximo ciclo. No JSON de teste, compare `run_id`, `terminal_receipt` e `species_totals`. Uma execução em combate interrompida antes do resultado retorna à última reserva gravada e não credita a simulação descartada. Para conferir v3, em uma nova raiz descartável execute o jogo normal sem script de fixture. Feche o shell usado para o teste para descartar suas variáveis de ambiente.

## Benchmark manual reproduzível

1. Na build debug, abra **Hero Lab → Performance → Combate com inimigos comuns**. Fixe resolução, VSync, seed 704, equipe, velocidade 1× e formação. Ligue colisão mútua, E08.1, ataques, skills, ataque da torre e reposição. Use Druid e Alchemist para observar áreas persistentes.
2. Rode 100, 200 e 500 comuns em casos separados. Use **F3** e o painel de Performance para registrar FPS e população. Em uma execução separada com o Profiler do editor, anote frame time quando disponível, queda de FPS sob áreas, duração e intervalo real de vivos. Separe o trecho com equipe viva de períodos de cerco. Documente hardware, build e duração.
3. Para o mapa de deduplicação, compare duas amostras no mesmo cenário contínuo com reposição. Pause a medição de desempenho e use o depurador com breakpoint em `RunProgress.record_kill` para inspecionar o tamanho de `_kills`. Registre junto a duração e o total de baixas. Retire o breakpoint antes de medir FPS.
4. No perfil v4 descartável, faça um encerramento de derrota e registre no Profiler o tempo inclusivo de `GameSession._on_run_finished` e `_write_test_snapshot`, quando disponível. Registre quantidade de espécies e tamanho do JSON. Use a mesma configuração para comparar nova tentativa após uma falha de gravação apenas se houver uma fixture controlada. Não extrapole essa latência para outros dispositivos.

A fundação acrescenta recursos de espécie compartilhados na carga, mapas em memória e uma gravação terminal de perfil experimental. O custo das traduções fica nas telas e nos eventos de troca de idioma. A meta de 500 comuns a 60 FPS em combate completo ainda precisa de medição comparável. Para contexto histórico, veja [auditoria P00](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p00-auditoria-tecnica.md).

## Balanço da P01 e próximo gate

P00, P01.1, P01.2 e P01.3 já tinham aceite formal nos respectivos escopos. A fundação hoje tem catálogo e contextos, baixa lógica e deltas, persistência v4 experimental e localização inicial em dois idiomas. A P01.4 encerra o trabalho previsto para a fundação, com o aceite integrado ainda pendente. Não houve mudança nas regras E11, no E08.1, nos cristais, nos pacotes ou nas maestrias.

Antes de ativar o v4 em produção, submeter o mapa de migração e a proteção de backup por plataforma, testar recuperação e rollout em perfis representativos e obter autorização explícita. As restituições, conversão para Ashes e valores originalmente pagos continuam fora desse gate. O crescimento do mapa de deduplicação, a latência de commit e 500 comuns a 60 FPS ainda aguardam medições.

Proposta inicial para P02, após aprovação.

1. Auditar as fontes e dependências do resolver atual e congelar casos de comparação de classe, torre, raridade legada, buffs e maestrias.
2. Introduzir o resolver compartilhado por classe e torre, incluindo fixos, percentuais, escopos e caps, com comparação isolada de básicos e skills.
3. Integrar os consumidores de run e Hero Lab e validar os 56 efeitos individuais, cooldowns, precisão fracionária, frequência, alcance e defesa. Tratar divergências de balanceamento com o desenvolvedor antes de adotar novos valores.

## Documentos consultados e revisões

- [operational-development-plan.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md) · `30bae504aebb1a8dca54457ac8128fab7d1852ce`
- [localization.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/localization.md) · `ee86895ff13e16115dbd7e753ae756a1508c9a39`
- [display-rendering.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/display-rendering.md) · `de634f8696666d7eb0016d5fb2713c7322ca6d48`
- [enemy-catalog.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-catalog.md) · `812d5dbf8b39293b55f513bbe3f683fc4cd1be18`
- [enemy-system-2.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/enemy-system-2.md) · `be9855e5184e8861bc7001ef64c887894ff5663c`
- [sanctuary-ux-ui.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/sanctuary-ux-ui.md) · `fc6ac957030d373a17c81d6964e6b7f4d2325d8a`
- [p00-auditoria-tecnica.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p00-auditoria-tecnica.md) · `455a23c0c11e776eee32d4dec858efcb0e98bcca`
- [p01-1-catalogo-especies-contexto-sessao.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p01-1-catalogo-especies-contexto-sessao.md) · `116d72a51a3af1776ee9bbd93e8c4f1f14e6de0f`
- [p01-2-evento-baixa-logica-deltas.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p01-2-evento-baixa-logica-deltas.md) · `b96dcd2648dc375e302a46d5e0fa2e68c42cb243`
- [p01-3-persistencia-transacional-migracao-teste.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p01-3-persistencia-transacional-migracao-teste.md) · `311ccec33a49484e632a2df2e2940be11c0ae8b5`

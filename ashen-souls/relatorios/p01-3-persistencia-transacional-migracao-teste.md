# Ashen Souls · P01.3 — Persistência transacional e migração de teste

**Implementado e testado tecnicamente em perfis descartáveis.** Ativação e migração de produção seguem sem autorização e estão desabilitadas. A P01.4 aguarda aprovação.

## Auditoria e arquitetura

Antes da alteração, `ProgressSave` lia v2/v3 e escrevia temporário, backup e rename. `GameSession._on_run_finished` publicava saldo e recorde em memória antes de confirmar o arquivo. `RunProgress` deduplica mortes e `ArenaCombat` reconcilia cristais antes de entregar `RunResult`. Reserva, ordem de compra, estoque, seed e revelações são controlados pelo leitor e pelas operações de `GameSession`. O `run_id` é o ciclo do perfil e pode reaparecer após uma interrupção antes do encerramento. Assim, ele ordena os commits mas, sozinho, não identifica a tentativa.

| Arquivo | Alteração |
| --- | --- |
| `scripts/session/progress_save.gd` | Leitura de documento, v4 testável, escrita validada e rotação de backup por temporário. O leitor normal continua aceitando v2/v3. |
| `scripts/session/game_session.gd` | `enable_transaction_test_profile`, `migrate_test_profile`, `_prepare_terminal_save`, `retry_terminal_save` e validação sem publicar estado. Reaproveita a restauração de loja, maestria, coleção e RNG. |
| `scripts/combat/arena_combat.gd` e `run_result.gd` | O resultado carrega o contexto original da execução. A arena já reconcilia a coleta antes de emitir o resultado. |
| `scripts/session/session_screen.gd` | O resumo existente exibe aviso enquanto houver gravação pendente. O botão já existente tenta novamente antes de devolver o controle à loja. |
| `tests/terminal_save.gd` | Fixtures v2/v3, recarga, isolamento, validação numérica e falhas controladas de arquivo. |

## Encerramento, recibo e retry

Em uma partida RUN de fixture, `GameSession` cria um nonce aleatório de 128 bits ao entrar em combate. O resultado é vinculado à arena de origem e a fase de resultados impede nova aplicação do mesmo sinal. O candidato terminal contém todos os dados do perfil, os cristais reconciliados, o recorde, os totais por espécie, o próximo ciclo com a loja renovada e o recibo com ciclo encerrado, nonce e desfecho. O último recibo, junto ao ciclo monotônico, basta para o fluxo com um escritor por perfil. Não há lista crescente de recibos.

A tentativa inicial ocorre automaticamente no encerramento lógico. O candidato tem cópia própria e a próxima tentativa o reutiliza byte a byte após serialização. O saldo e o recibo só são publicados em memória após validação e leitura de volta do perfil. Se a escrita relatar falha depois da publicação efetiva, a comparação do snapshot inteiro confirma o commit. Se a gravação continuar pendente, a sessão permanece nos resultados e bloqueia as operações de loja. Um ciclo posterior válido em disco bloqueia a repetição de um candidato velho.

Somente IDs elegíveis do catálogo entram nos totais. Valores devem ser inteiros positivos em faixa de 32 bits com sinal. Totais sem histórico são representados pela ausência de chave. O chefe provisório continua dando cristais. Lab e diagnóstico não consolidam. Abandono segue a renovação anterior, descartando os deltas. Se o processo terminar antes do commit, o próximo carregamento usa as reservas e o progresso do último perfil válido, sem retomar a simulação. Após o commit, a recarga abre o ciclo seguinte.

## Formato, backup e migração

A versão de teste v4 acrescenta apenas `species_totals` e `terminal_receipt` ao snapshot legado, mantendo `run_id` como ciclo. A migração explícita lê a fixture v2/v3 pelo validador, conserva os campos e grava v4 com totais e recibo vazios. A cópia `.pre-v4` guarda os bytes da origem. Reexecutar a migração num v4 válido não regrava o arquivo. O runtime de produção continua no v3.

Exemplo sintético v3 com uma reserva e um herói revelado.

```json
{"version":3,"shop_layout":1,"mastery":19,"coins":2,"acquired":[],"bought":[0],"drawn":["knight"],"opened":[0],"rarities":[0],"seed":704,"draw_state":"875124","collection":{"knight/0":1},"unread":[],"run_id":9,"best_level":2}
```

Exemplo sintético v4 após uma derrota normal no ciclo 9.

```json
{"version":4,"shop_layout":1,"mastery":21,"coins":5,"acquired":[],"bought":[],"drawn":[],"opened":[],"rarities":[],"seed":0,"draw_state":"","collection":{"knight/0":1},"unread":[],"run_id":10,"best_level":2,"run_discoveries":[],"species_totals":{"bone_spider":1},"terminal_receipt":{"cycle":9,"attempt":"0123456789abcdef0123456789abcdef","outcome":2}}
```

A escrita valida o candidato, grava e fecha o temporário no mesmo diretório, lê e valida esse arquivo, rotaciona apenas um principal validado para backup por cópia temporária e rename, e publica o principal com rename. Uma origem inválida nunca substitui um backup válido. Se o principal estiver faltando ou ilegível, o backup só é usado após passar pelo mesmo validador do perfil. Sem perfil recuperável, o sistema informa a falha e suspende a escrita. Versão desconhecida no principal bloqueia a substituição mesmo havendo backup recuperável.

A fixture ampliada serializada ocupou **4.087 bytes**, com 89 compras de maestria, reservas, coleção, 39 totais no maior valor aceito e recibo. O limite de **64 KiB** foi mantido e é aplicado antes da publicação do v4. Essa medição descreve a fixture, não um máximo provado para todos os dados futuros.

## Matriz de aceite

| Critérios | Evidência observada |
| --- | --- |
| 1–3 · Vitória, derrota normal e simultânea | `terminal_save.gd` terminou a arena por cada caminho. Saldo legado e delta foram somados. A morte da torre no mesmo passo do chefe decidiu derrota. `progression.gd` também passou. |
| 4–7 · Reexecução, recarga, resultados e identidade | Duplicatas de callback e retry durante e após commit mantiveram saldo e arquivo. Sair dos resultados abriu o ciclo gravado. Recarga preservou o perfil sem crédito adicional. Ciclos consecutivos tiveram nonces distintos. A apresentação usa o resultado já existente. |
| 8–9 · Abandono e interrupção | Abandono renovou a loja e descartou deltas. Encerramento simulado por descarte da sessão em combate e reabertura restaurou perfil, reservas e elenco. Nenhum processo foi morto durante a escrita. |
| 10–12 · Falha, retry e erro depois do commit | Falha antes de escrever injetada, diretório bloqueando a criação do temporário, falha na publicação do backup e erro retornado depois de commit efetivo. Candidato e último principal ficaram intactos antes do commit. Retry consolidou uma vez e a confirmação por leitura reconheceu a gravação efetiva. |
| 13–15 · Backup, inválidos e versão desconhecida | Principal corrompido recuperado via backup. Diretório no caminho do principal bloqueou a publicação e preservou backup. Candidato inválido foi rejeitado sem mudar principal/backup. Sem origem recuperável, houve aviso e bloqueio. Versão 99 com backup ficou protegida. |
| 16–18 · Preservação v2/v3 e migração | Comparação completa dos campos legados após migração, backup da origem, recarga e segunda migração sem alteração. A fixture v3 inclui as 56 maestrias individuais, as 33 globais, reservas ordenadas, raridade, seed, RNG, coleção e recorde. Ambas as fixtures migraram com totais vazios. |
| 19–22 · Isolamento, economia e chefe provisório | Resultados de Lab e diagnóstico mantiveram o perfil de teste intacto. Chefe provisório gerou o cristal e ficou fora do Bestiário. Testes de cristais e E11 passaram. A fixture foi executada com perfil temporário e nenhum caminho de save real foi utilizado. |

**Testes executados.** Importação headless e `GODOT_SMOKE_OK`. `GODOT_TERMINAL_SAVE_OK` com `--script res://tests/terminal_save.gd -- --p01-3-test`. Passaram também `GODOT_MASTERY_OK`, `GODOT_SANCTUARY_OK`, `GODOT_PROGRESSION_OK`, `GODOT_CRYSTALS_OK` e `GODOT_ENEMY_AI_OK`. Cada processo teve limite de 29 s. As primeiras execuções da fixture expuseram um nome incorreto de erro e comparações estritas entre inteiros literais e números do JSON. Corrigidas as verificações, a execução final completou sem erros de script. Diff revisado. Sem build ou exportação.

## Limites, rollback e próximo passo

O fluxo usa rename local e leitura de volta em Windows. A confirmação significa que o arquivo publicado estava legível com conteúdo íntegro na revisão feita pelo jogo. Não houve teste de perda de energia, falha física de armazenamento, concorrência de escritores ou encerramento forçado em cada instrução. Se o principal for corrompido depois de um commit e só restar o backup anterior, a recuperação pode voltar àquele estado anterior. A proteção usa um escritor por perfil e não implementa locking multiprocesso. Arquivos temporários remanescentes após interrupção não são tratados como perfis válidos.

A consolidação ocorre somente no encerramento, sem I/O por baixa, timer de autosave ou processamento por frame. O trabalho adicional é proporcional aos dados do perfil e aos IDs de espécies distintos. Latência e FPS não foram medidos. As políticas de restituição e a prova de preços históricos seguem pendentes. Nenhuma conversão de moeda ou progresso retroativo foi aplicada.

A ativação exige build debug, argumento explícito `--p01-3-test`, configuração antes de entrar na árvore e um identificador de fixture de 32 caracteres hexadecimais. A sessão deriva o arquivo sob `user://p01-3-fixtures/`. Nas execuções, todo `user://` e os diretórios de configuração foram redirecionados a diretórios temporários. **Rollback operacional:** executar sem a ativação de fixture mantém o caminho e o leitor normais. Se for preciso reverter uma fixture, usar a cópia `.pre-v4` ou backup validado no diretório descartável. Reversão de código deve selecionar apenas os hunks desta etapa e preservar as alterações locais anteriores.

Playtest sugerido em perfil descartável: encerrar uma vitória e uma derrota, observar o saldo após confirmação, repetir a tentativa com falha injetada e reabrir o perfil. A P01.4 proposta cobre chaves en/pt-BR, fallback e validação integrada da fundação. Nenhuma alteração de saves reais ou da economia integra essa proposta sem autorização específica.

## Documentos consultados

- [operational-development-plan.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md) · `49c56e5e1986adbc5a9cb3b90566533631b03908`
- [p00-auditoria-tecnica.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p00-auditoria-tecnica.md) · `455a23c0c11e776eee32d4dec858efcb0e98bcca`
- [p01-1-catalogo-especies-contexto-sessao.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p01-1-catalogo-especies-contexto-sessao.md) · `116d72a51a3af1776ee9bbd93e8c4f1f14e6de0f`
- [p01-2-evento-baixa-logica-deltas.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p01-2-evento-baixa-logica-deltas.md) · `b96dcd2648dc375e302a46d5e0fa2e68c42cb243`
- [bestiary-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/bestiary-system.md) · `019295d5d56925525b6782a16365d7f61e5d1650`
- [ashes-system.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/ashes-system.md) · `719c4a52c3ac9a15cb43a3a5aeed4463686957cb`
- [run-progression.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/run-progression.md) · `8387dcc2708a51ca9eebe9490d9d139af7ab4011`
- [mastery-tree.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/mastery-tree.md) · `f28fc7c410190709aa2c5166e56baac2d767fbaa`
- [hero-soul-mastery.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/hero-soul-mastery.md) · `6cd2708046faffea101e71c3128d44daeabefe7b`

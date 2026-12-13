# P03.1 — Estrutura da jornada e Director inicial

## Entrega

O playtest isolado usa a cena de arena e a `ArenaCombat` no contexto `DIAGNOSTIC`, com a mesma torre, heróis, Attribute Resolver e inimigos E11 com E08.1. A partida do Santuário e o Hero Lab continuam com seus fluxos atuais. O slice não abre um perfil de jogo nem concede cristais, contratos ou recursos permanentes.

- `scripts/combat/combat_journey.gd` governa preparação, horda, chefe, confirmação, transição e encerramento. O tempo de combate inclui a transição ativa, e o relógio de horda conta somente a horda da profundidade atual. Pausa e confirmação congelam a simulação. A queda da torre prevalece no mesmo passo lógico.
- `scripts/combat/journey_depth.gd` define a configuração e a composição dos grupos. `ArenaCombat` e `LightweightEnemyGroup.spawn_approaching` reutilizam rotas externas, checagens de ocupação, animações e o chefe provisório. Se a rota do chefe estiver bloqueada, a arena mantém a luta dos sobreviventes e tenta posicioná-lo novamente a cada 0,25 s.
- A Profundidade I tem 240 s de horda, chefe e confirmação sem prêmio. A transição ativa de 10 s preserva a arena e permite que os sobreviventes continuem lutando. A Profundidade II reinicia apenas o relógio de horda e usa o mesmo pool provisório. O slice termina ao completar sua segunda horda, sem encerrar a jornada como vitória. As posições III–V estão reservadas na configuração.
- `tools/playtest_p03_1.gd` abre o diagnóstico e exibe o HUD EN/PT-BR. `tests/journey_slice.gd` valida o fluxo com tempo simulado e integra `tools/validate.py`.

Referências de design. [Plano Operacional](../operational-development-plan.md) · [Run Progression](../run-progression.md) · [Enemy Catalog](../enemy-catalog.md) · [Boss System](../boss-system.md).

## Parâmetros provisórios

| Parâmetro | Valor |
| --- | --- |
| Pool | `bone_spider` (custo 1), `branch_golem` (custo 2), ambos com ficha fixa do perfil E11 |
| Emissão | Uma tentativa de grupo a cada 4 s de horda ativa |
| Orçamento | Cresce de 1 a 3 ao longo da horda, em pontos inteiros por emissão |
| Limites | Até 2 comuns por emissão e 18 comuns simultâneos, incluindo os que ainda se aproximam |
| Rotas | Quatro lados externos da arena, selecionáveis por profundidade |

Cada emissão descarta saldo e tentativas bloqueadas. A pausa mantém o tempo restante até a próxima emissão e a transição inicia um novo intervalo. O limite de 18 serve à fixture e não constitui um limite aprovado de produção.

## Evidências

- **Estados e relógios:** `GODOT_JOURNEY_SLICE_OK`. Valida 240 s, pausa, cap, chefe único, horda bloqueada no confronto, recompensa idempotente, derrota simultânea, preservação de entidades, posições, HP, ficha, escudo e duração, além de retomada sem emissão acumulada.
- **Combate real acelerado:** seed 704, equipe padrão da arena. Recompensa em 246,65 s de simulação, com 24 HP na torre. Entrada na Profundidade II em 256,65 s, com 20 HP após combate dos sobreviventes durante a transição. Uma execução, sem inferência sobre balanceamento geral ou FPS sustentado.
- **Regressões:** combate, IA, progressão, sessão, habilidades e localização passaram em verificações focadas. A validação padrão passou por importação e inicialização e continua bloqueada pela falha preexistente de `tests/heroes.gd` no cenário letal do Mage. O HUD PT-BR foi inspecionado em execução gráfica, com início e pausa/retomada verificados.

## Playtest

Na raiz do jogo, abra com Godot 4.7.2. Use o caminho do seu executável se `godot` não estiver no PATH.

```powershell
godot --path . --script res://tools/playtest_p03_1.gd -- --locale=pt_BR
```

Use `--locale=en` para inglês. Clique em **Iniciar combate**, pause e retome durante a horda e confira o cronômetro. Aos 4 minutos ativos, observe o chefe e verifique que os comuns sobreviventes continuam presentes sem novas emissões ordinárias. Derrote o chefe, confirme **Continuar** e compare torre, heróis e sobreviventes antes e depois da transição. Os controles de velocidade do editor podem abreviar o playtest.

## P03.2, após aprovação

Medir emitidos, vivos, tentativas recusadas por cap/rota, tempo para matar, HP da torre e perdas de heróis em várias seeds e equipes. Começar pela cadência e pelo orçamento por profundidade, variar um parâmetro por vez e observar densidade aos 60/120/180/240 s. Calibrar os custos e pesos com as fichas fixas do catálogo e validar o custo de física antes de propor cap de produção. Os riscos abertos são sensibilidade à composição e às rotas ocupadas e pressão residual na transição. O resultado da seed 704 não define metas de balanceamento ou desempenho.

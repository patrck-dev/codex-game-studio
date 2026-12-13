# P03.2 — Catálogo de inimigos e Enemy Director

## Entrega

O playtest em contexto `DIAGNOSTIC` percorre as profundidades I–V. Cada uma tem 240 s de horda, o chefe provisório existente, confirmação sem prêmio e 10 s de transição ativa. Sobreviventes, HP, posições, projéteis e efeitos permanecem na arena. Após a confirmação da Depth V, o fluxo encerra o teste sem vitória definitiva. O Santuário e o Hero Lab continuam no fluxo legado. O teste não abre perfil de jogo nem concede recursos permanentes.

- `data/enemies/species_catalog.tres` e `EnemySpecies` associam aos IDs e sprites existentes as 30 fichas fixas, níveis, Threat Cost e tipos. `EnemyStats` preserva ATK fracionário. Os alcances por tipo são 32 px melee e 64 px ranged com a geometria E11 vigente.
- `LightweightEnemyGroup` conserva o ataque imediato melee. Para as nove espécies ranged, `ArenaCombat` reutiliza `CombatProjectile`, com alvo único, dano e autoria capturados no disparo. O projétil segue um herói vivo ou mira um ponto da base da torre. Não redireciona ao perder um herói e pode atingir após a morte do atirador.
- `JourneyDepth` escolhe espécies elegíveis e acessíveis no orçamento do grupo. Respeita a capacidade, incluindo comuns ainda em aproximação. Reserva de rota bloqueada e saldo de emissão são descartados; durante o chefe não há emissão ordinária. A equipe e o poder do jogador não influenciam as fichas ou o orçamento.
- `tools/playtest_p03_1.gd` permanece como ponto de entrada, com `--depth=1..5`, `--seed` e `--sample`. O HUD indica em PT-BR e EN o início da profundidade escolhida e o encerramento do teste.

Referências. [Enemy Catalog](../enemy-catalog.md) · [Run Progression](../run-progression.md) · [Plano Operacional](../operational-development-plan.md) · [Relatório P03.1](p03-1-estrutura-jornada-director-inicial.md).

## Parâmetros provisórios

| Depth | Níveis novos | Secundários | Orçamento inicial → final | Cap de comuns |
| --- | --- | --- | --- | --- |
| I | 1–2 | — | 1 → 5 | 16 |
| II | 3–4 | 1–2 | 3 → 8 | 18 |
| III | 5–6 | 3–4 | 5 → 11 | 20 |
| IV | 7–8 | 5–6 | 7 → 14 | 22 |
| V | 9–10 | 7–8 | 9 → 17 | 24 |

Intervalo de 6,0 a 4,75 s e limite de 1 a 2 comuns por emissão, interpolados durante a horda. Pesos por espécie para secundário, nível novo mais baixo e nível novo mais alto, respectivamente, nos marcos 0/80/160/240 s: `(3,2,0)`, `(2,5,1)`, `(1,4,4)`, `(1,2,6)`. O Threat Cost de cada espécie começa igual ao nível. As quatro rotas externas podem ser configuradas por profundidade. Projéteis viajam a 180 px/s. A capacidade é um limite de teste, sem validação de desempenho como cap de produção.

## Evidências

- `GODOT_ENEMY_DIRECTOR_OK` comparou 30/30 fichas com a tabela oficial e conferiu os cinco pools. Cobriu orçamento, elegibilidade, cap, rota sem saída, recusa sem dívida, dano melee de 0,5, projéteis de 0,7 contra herói e torre, dano após morte do atirador, baixa única e isolamento.
- `GODOT_JOURNEY_SLICE_OK` cobriu as cinco profundidades por tempo simulado, bloqueio e repetição de rota do chefe, pausa, preservação de HP/efeitos, derrota simultânea e fechamento sem vitória. O HUD foi inspecionado em execução gráfica PT-BR entrando diretamente na Depth V.
- **Mage:** a instrumentação mostrou a morte correta do Mage e preservação do projétil, mas a torre já havia perdido 1 HP durante a busca escalonada de alvo do E11. A fixture colocava o inimigo na direção da torre. O teste agora inicia a aquisição pelo lado oposto à torre, conserva todas as asserções e passa com `GODOT_HEROES_OK`. A IA de produção permaneceu com a mesma lógica de aquisição.
- Importação, cena inicial e regressões focadas de combate, IA, progressão, sessão, maestrias, Attribute Resolver, localização e Santuário passaram. A suíte padrão alcança o B04 e ainda falha na expectativa preexistente da seed 21. O resultado observado foi derrota em 92,43 s, igual ao registro anterior. Execuções focadas e amostras respeitaram o limite de 29 s por processo do Godot.

### Amostra de pressão

Seed 704, entradas diretas, equipe padrão Knight/Mage/Archer e torre com 30 HP, sem reposicionamento. Pico inclui comuns em aproximação. Eliminações contam apenas comuns.

| Depth | Tempo e ponto observado | Comuns vivos / pico | Eliminações | HP da torre | Perdas de heróis |
| --- | --- | --- | --- | --- | --- |
| I | 240,00 s, chegada do chefe | 3 / 6 | 64 | 25,10 | 1 |
| I | 263,68 s, confirmação | 0 / 6 | 67 | 25,10 | 2 |
| III | 240,00 s, chegada do chefe | 5 / 6 | 60 | 24,00 | 2 |
| III | 265,85 s, derrota | 0 / 6 | 65 | 0,00 | 3 |
| V | 94,15 s, derrota na horda | 5 / 5 | 11 | 0,00 | 3 |

A emissão inicial de 5,0 → 3,5 s foi desacelerada para 6,0 → 4,75 s durante a calibração. A amostra final mostra que a pressão nas profundidades altas aparece com poucos comuns vivos. O próximo ajuste deve comparar cadência e composição antes de subir o cap. A equipe inicial sem recompensas ainda não concluiu a jornada inteira em combate natural. O percurso completo foi validado em simulação de estados. Não foi medido FPS sustentado.

## Playtest comparável

Na raiz do projeto, com Godot 4.7.2:

```powershell
godot --path . --script res://tools/playtest_p03_1.gd -- --locale=pt_BR --depth=1 --seed=704 --sample
```

Troque `--depth` para iniciar pela profundidade desejada, sempre com a equipe e a torre iniciais. Use velocidade 1× e não reposicione para reproduzir a referência. Compare as linhas `P03_SAMPLE` aos 60/120/180/240 s de horda e na mudança de fase. Registre vivos, pico, eliminações, HP e perdas. Para avaliar reposicionamento, repita com a mesma seed e anote as ações. Em calibração futura, altere um parâmetro por vez sem trocar fichas e repita em outras seeds. A aprovação da P03 permanece pendente.

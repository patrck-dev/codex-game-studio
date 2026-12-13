# P05 — Ashes, Barra de Almas e escolhas roguelike

## Entrega

O launcher `tools/playtest_p04.gd` abre a P05 na mesma loja descartável e na mesma ArenaCombat da jornada P03. O fluxo legado continua usando sua coleta de cristais. Na jornada isolada, cada baixa lógica de um comum cria uma brasa de valor 1, com o salto, atraso de 1 s e voo para a torre do coletor existente. O chefe provisório não entrega Ashes nem contrato.

- `SoulChoices` separa total da jornada, progresso da barra e saldo salvo. A barra visual usa 10 Ashes iniciais e +10 por escolha, com ambos os parâmetros configuráveis. Cada escolha deduz somente seu limiar temporário. O excedente mantém a fila em pausa, com nova oferta após cada escolha. Cada oferta tem três IDs distintos, com pesos por categoria, HP, heróis vivos e tier por profundidade renormalizados entre os IDs habilitados. O cancelamento preserva os IDs e o RNG.
- `SoulChoiceOverlay` exibe cartas e um círculo no mundo. Clique esquerdo dentro da área de combate visível confirma. ESC e clique direito voltam à oferta. A mira e a oferta congelam relógios, IA, spawns, projéteis, cooldowns, buffs, áreas e coleta. O drag em curso é cancelado e os controles de pausa ficam indisponíveis até a escolha terminar.
- O perfil descartável da P04 grava Ashes e avanço do ciclo na mesma transação de terminal. Derrota e encerramento normal do slice reconciliam drops pendentes sem novos créditos de barra ou cartas. O fim da Depth V continua sendo o encerramento do teste. Abandonar pela pausa manual ou interromper antes do terminal descarta o progresso da jornada e preserva as reservas preparadas para recomeçar.
- O ponto de recrutamento usa os marcadores existentes e uma busca geométrica quando estão ocupados. A oferta de contrato exige posição válida para as classes que podem ser sorteadas, preservando o tier e a distribuição uniforme. Essa busca é provisória e não constitui cap de equipe. Meteor, Inferno e Tower Restoration sustentam três opções mesmo com zero heróis, todas as posições bloqueadas e Sacred Repairs no cap.

### Efeitos habilitados

| Carta | Resolução |
| --- | --- |
| Meteor Shower | 5 de dano, uma vez, raio de 100 px |
| Inferno | 2 de dano por segundo no raio de 85 px, seis pulsos em t=1…6 s ativos |
| Divine Healing | 60% do HP máximo dos heróis vivos no raio de 100 px |
| Tower Restoration | 25% do HP máximo da torre, imediato |
| Sacred Repairs | 0,5% do HP máximo da torre por segundo ativo por aquisição, até duas |
| Reincarnate Knight | Um Cavaleiro, sem cobrança |
| Soul Contract Comum, Raro e Épico | Um herói aleatório T1, T2 ou T3, respectivamente, sem cobrança ou desbloqueio da loja |

Referências. [Ashes](../ashes-system.md) · [Roguelike Cards](../roguelike-cards.md) · [Plano Operacional](../operational-development-plan.md) · [Playtest isolado da P04](p04-soul-contracts.md).

## Evidências

- `GODOT_SOUL_CHOICES_OK` verificou coleta única, 10/20/30, excedente, IDs distintos, pesos, cancelamento, cliques repetidos, pausa de relógios e sistemas de combate, efeitos das nove cartas, cap da passiva, prioridade do chefe, reconciliação e crédito terminal único com recarga.
- `GODOT_P05_VISUAL_OK` verificou no Godot gráfico em PT-BR a oferta, a mira, os dois cancelamentos, o clique válido, a retomada e o abandono sem alteração do perfil. A fixture gráfica alimentou diretamente a barra para cobrir os estados. Em uma execução separada com combate real acelerado, a seed 704 abriu a primeira oferta ao absorver a 10ª Ashes, aos 75,53 s simulados.
- Passaram as regressões focadas de coleta legada, jornada, contratos, progressão, reposicionamento, habilidades e persistência terminal P01, além de `GODOT_SMOKE_OK`. Perfis descartáveis, com limite de 29 s por processo de verificação. Não foi executada uma suíte ampla.

## Playtest

Use o comando PowerShell e a raiz descartável do [relatório P04](p04-soul-contracts.md) com `res://tools/playtest_p04.gd -- --locale=pt_BR`. Para inglês, passe `--locale=en`. Reserve um contrato, prepare os heróis e confirme **Batalhar**. Aguarde a absorção das brasas. Ao abrir uma oferta com mira, cancele uma vez, confira os mesmos IDs na tela e depois confirme um ponto visível. Em pausa manual, **Abandonar jornada** preserva as reservas sem crédito. Para verificar o crédito, termine normalmente, confira o saldo na loja e reabra com a mesma raiz.

Pesos, cadência de escolhas e a busca de posições precisam de playtest com outras seeds e composições. A amostra não estabelece balanceamento permanente ou FPS sustentado. O restante do catálogo, XP e recompensas definitivas seguem para suas etapas próprias. A P05 aguarda aprovação.

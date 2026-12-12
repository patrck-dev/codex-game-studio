# Ashen Souls — Run Progression 1.0

**12/12/2026 — Direção de produto aprovada; implementação e balanceamento pendentes.** Complementa o [Master GDD 0.18](index.html). Não reiniciar o protótipo nem confundir especificação com código entregue.

## Visão e loop
Tower Defense + Horde Survival + Auto Battler + Roguelite, single-player PC, Godot, pixel art medieval sombria. O Demon Lord exterminou os heróis que honravam seus reinos. O jogador reencarna esses heróis para proteger a torre, recupera seu poder e avança até derrotar o responsável. Battle é o único modo inicialmente.
Santuário (melhorias globais, Heroes, Relics e contratos) → preparar contratos → entrar na arena/reencarnar → Batalhar → hordas, níveis, escolhas, eventos e chefes → vitória/derrota → resultados → progressão permanente → próxima tentativa.
- Run: heróis reencarnados, XP e níveis 1–5, escolhas passivas temporárias e efeitos ativos, eventos, profundidade e chefes.
- Persistente: Ashes, Hero Ashes, almas despertas, maestrias globais e individuais, coleção de relíquias, desbloqueios e recordes.
- Torre destruída encerra a run; Demon Lord derrotado com torre viva é vitória. Preservar precedência de derrota simultânea como baseline técnico. Não assumir que o chefe atual é o Demon Lord final.
- A batalha deve variar com as escolhas e o avanço em partidas anteriores. Desbloqueios de conteúdo por profundidade são direção a detalhar, não catálogo definido.
- Profundidade (Run Depth) é distinta de nível de herói, tier de classe, nível de inimigo e dificuldade do chefe. Após derrotar chefes, o cenário muda suavemente sem reiniciar entidades, simulação, posições ou buffs. Priorizar transições visuais (chão, decoração, iluminação, paleta, partículas, áudio); biomas e regras ambientais a definir.
- Separar progressão da Soul Bar (Ashes coletadas), XP (participação) e dificuldade (tempo/profundidade/marcos, hipótese de implementação aprovada como direção). A curva, gatilhos e substituição da escala legada L1–L10 exigem design; manter runtime existente até migração autorizada. Não converter automaticamente os antigos limiares de cristais em profundidades.
- Referências: Booster Pack Heroes (recrutamento/defesa), Risk of Rain 2 (escalonamento), The Binding of Isaac (variedade), Hades (metaprogressão).

## Chefes
| Caveiras | Papel | Recompensas |
|---|---|---|
| 1 | Chefe intermediário | Ashes/Hero Ashes conforme regras futuras |
| 2 | Chefe superior | Hero Ashes e baú com possibilidade de relíquia |
| 3 | Grande marco de dificuldade | Hero Ashes e outras recompensas a definir |

Mostrar 1–3 ícones de caveira acima de cada chefe durante batalha. A dificuldade representa ameaça e complexidade, não apenas HP. Mecânicas, classificação do catálogo existente, número/ordem dos chefes, regras do baú, probabilidades e chefe final ainda requerem especificação. Demon Lord é confronto singular com apresentação e mecânicas próprias; pós-vitória indefinido.

## Validação futura
Verificar transições sem reset, morte lógica única, resultados idempotentes, preservação de recompensas e separação de progressão; usar combate real e Hero Lab para testes sem modificar saves. Medir pacing, causas de derrota, diversidade, duração e desempenho. Preservar Enemy System 2.0 aprovado e seu objetivo de desempenho (500 comuns em combate completo a 60 FPS, medição pendente).

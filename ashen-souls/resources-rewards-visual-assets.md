# Ashen Souls — Resources, Objects & Rewards · Visual Assets 1.0

**13/12/2026 — Categoria 03 do roadmap visual.** Versões originais produzidas pelo desenvolvedor no PixelLab/Aseprite, recebidas em ZIP e processadas. Este documento complementa [Ashes System](ashes-system.md), [Soul Contracts](soul-contracts.md), [Boss System](boss-system.md) e [Relic System](relic-system.md); não modifica mecânicas, recompensas, saves ou runtime.

## Inventário e validação

| Asset | Canvas original por elemento | Caixa alfa (x0,y0,x1,y1; limite final exclusivo) | Uso |
|---|---|---|---|
| Ashes | 64×64 | 7,4,54,52 | Coletável da arena e recompensa |
| Hero Soul | 64×64 | 14,2,51,53 | Interface de recursos e recompensa |
| Gold | 64×64 | 7,13,59,53 | Economia do Santuário |
| Soul Contract Common | 64×64 | 4,5,56,59 | Loja, reserva e recompensa |
| Soul Contract Rare | 64×64 | 4,5,60,59 | Idem |
| Soul Contract Epic | 64×64 | 5,4,62,62 | Idem |
| Boss Reward Chest — closed | 128×128 | 9,24,119,111 | Estado fechado |
| Boss Reward Chest — unlocking | 128×128 | 5,23,115,111 | Entreaberto |
| Boss Reward Chest — opening | 128×128 | 9,12,118,113 | Abertura parcial |
| Boss Reward Chest — open | 128×128 | 6,3,115,113 | Aberto |

Fonte: ZIP “Ashes, hero soul, gold, contracts and boss chest.zip”. Duas folhas PNG RGBA: “Ashes, hero soul, gold and contracts.png” (192×128, grade 3×2) e “Boss Reward Chest.png” (256×256, grade 2×2). Dois arquivos .aseprite com cabeçalho válido, profundidade 32 bits e um frame contendo a folha completa; não são timelines animadas. Originais preservados byte a byte. Dez PNGs individuais recortados em ordem esquerda-direita, cima-baixo; alfa mínimo 0, máximo 255 em todos; caixas alfa não tocam bordas; reconstrução das duas folhas reproduz integralmente os bytes RGBA decodificados. Sem redimensionamento, interpolação, remoção de fundo ou recentralização.

## Direção artística e dependências

- **Ashes:** montículo cinza-prateado com fragmentos ascendentes, sem cristal e sem raridades. Cada inimigo comum gera um coletável de valor 1 conforme design vigente. Canvas original 64×64; testar tamanho de exibição de referência 16×16 na arena, sem alterar o master. Priorizar leitura em hordas e evitar luz, shader complexo ou partículas individuais por drop. Brilho já pintado; modulação compartilhada opcional; coleta procedural e feedback conforme resolver autorizado. Não antecipar substituição dos cristais legados.
- **Hero Souls:** chama espiritual ciano com núcleo claro; recurso universal, não associado a uma classe específica. **Gold:** pilha de moedas douradas com símbolo gravado. Ambas são representações de UI/recompensa, não novos coletáveis físicos. Tamanho de exibição proposto 32×32, a validar. Reutilizar ícones monocromáticos da biblioteca em HUD compacto e contadores.
- **Soul Contracts:** pergaminhos da mesma família, selo cinza (Common), azul (Rare), magenta (Epic); cores acompanhadas de identificação textual/localizada. Canvas 64×64. Reutilizar os ícones de contrato existentes em contextos compactos. Revelação por animação de interface compartilhada, com sprite oficial do herói; contrato consumido automaticamente, sem ação manual de abrir pacote, sem criar raridade individual de herói.
- **Boss Reward Chest:** madeira escura, ferragens, ornamento dourado de caveira e tecido bordô. Um único modelo compartilhado para chefes regulares; quatro estados, ordem 01–04. Recompensa em modal pausado após morte lógica do chefe; Continue confirma uma única vez o resultado fixado, conforme Boss System. Animação não concede recursos nem cria confirmação adicional. Caveiras de dificuldade externas, reutilizando biblioteca. Tesouro visível é simbólico, não garante moedas, gemas ou relíquia; relíquias apenas em chefes de duas caveiras conforme regras aprovadas. Recompensa de Demon Lord ainda a definir. Validar estabilidade da base (caixas alfa têm pequenas diferenças), pivot, tempo de animação e leitura em UI.
- **Revelação de recompensa/relíquia:** modulação e efeitos compartilhados; moldura de descoberta remetida à Categoria 05 UI Kit. Usar 20 ícones de relíquias existentes, texto localizado e quantidades renderizadas em runtime. Não criar novas relíquias, raridades ou recursos.

## Arquivos e gate

Pacote preparado `ashen-souls-resources-rewards-final.zip` com 17 arquivos, caminhos relativos à raiz do repositório:

- `ashen-souls/resources-rewards/resources-contracts/source/{spritesheet.png,project.aseprite}`, `frames/{ashes,hero-soul,gold,soul-contract-common,soul-contract-rare,soul-contract-epic}.png`.
- `ashen-souls/resources-rewards/boss-reward-chest/source/{spritesheet.png,project.aseprite}`, `frames/{01-closed,02-unlocking,03-opening,04-open}.png`.
- `ashen-souls/resources-rewards/references/concept.png` (prancha conceitual histórica, não asset de runtime).
- `ashen-souls/resources-rewards/manifest.json` (dimensões, caixas alfa, bordas, SHA-256), `README.md`.

- [x] Produção artística dos seis recursos/contratos e quatro estados do baú.
- [x] Recebimento dos originais PNG/Aseprite; separação e integridade dos dez PNGs.
- [x] Preservação de originais e referência conceitual em pacote organizado.
- [x] Dependências técnicas e inventário documentados.
- [ ] Publicar binários, manifesto e README no repositório; os caminhos acima são propostos, não comprovação de presença no GitHub.
- [ ] Validar escala, leitura de Ashes sob carga, cadência e pivot do baú, animações de interface e integração no gate autorizado.

**Status:** produção e processamento concluídos; documentação publicada; arquivamento de binários e validação no jogo pendentes. Categoria 02 também mantém sua pendência de publicação de binários. Não antecipar migrações.

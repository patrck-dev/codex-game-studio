# Ashen Souls — Card illustrations atlas

**15/12/2026 — Mapeamento do PNG entregue pelo desenvolvedor.** Fonte de design: [Roguelike Cards 1.3](roguelike-cards.md). Este documento especifica exclusivamente o atlas visual, não altera regras, balanceamento nem runtime.

## Arquivo e geometria

- Arquivo original: `cards-illustrations.png` (PNG indexado com transparência binária; 256 × 512 px).
- SHA-256 do original: `42e389af5366b2e4c4a3464fe36931e9120ad2369ce47116b51a5a6b09b856f5`.
- Grade: 4 colunas × 8 linhas; célula 64 × 64 px; sem espaçamento entre células ou offset externo.
- Origem superior esquerda; frame, linha e coluna começam em zero. Ordem por linha, da esquerda para a direita. 31 células ocupadas; frame 31 reservado/vazio.
- Manifesto de máquina: [card-illustrations-manifest.json](card-illustrations-manifest.json). `asset_key` é a chave do asset, não uma afirmação sobre os IDs internos existentes no runtime.
- PNG atualizado no repositório: [cards/images/cards-illustrations.png](cards/images/cards-illustrations.png). Importar sem recorte ou reordenação e conferir o hash acima.

## Mapeamento exato

| Frame (0-based) | Linha (0-based) | Coluna (0-based) | Carta | Categoria | Região (x, y, w, h) |
|---:|---:|---:|---|---|---|
| 0 | 0 | 0 | Meteor Shower | active-offensive | `Rect2i(0, 0, 64, 64)` |
| 1 | 0 | 1 | Thunderstrike | active-offensive | `Rect2i(64, 0, 64, 64)` |
| 2 | 0 | 2 | Fire Tornado (arte de Inferno provisória) | active-offensive | `Rect2i(128, 0, 64, 64)` |
| 3 | 0 | 3 | Freeze | active-offensive | `Rect2i(192, 0, 64, 64)` |
| 4 | 1 | 0 | Black Hole | active-offensive | `Rect2i(0, 64, 64, 64)` |
| 5 | 1 | 1 | Skeleton Army (arte de Arrow Rain provisória) | active-offensive | `Rect2i(64, 64, 64, 64)` |
| 6 | 1 | 2 | Divine Healing | active-support | `Rect2i(128, 64, 64, 64)` |
| 7 | 1 | 3 | Sacred Ground | active-support | `Rect2i(192, 64, 64, 64)` |
| 8 | 2 | 0 | Battle Fury | active-support | `Rect2i(0, 128, 64, 64)` |
| 9 | 2 | 1 | Guardian's Blessing | active-support | `Rect2i(64, 128, 64, 64)` |
| 10 | 2 | 2 | Tower Restoration | active-support | `Rect2i(128, 128, 64, 64)` |
| 11 | 2 | 3 | Arcane Renewal | active-support | `Rect2i(192, 128, 64, 64)` |
| 12 | 3 | 0 | Vitality | passive-hero | `Rect2i(0, 192, 64, 64)` |
| 13 | 3 | 1 | Warrior's Might | passive-hero | `Rect2i(64, 192, 64, 64)` |
| 14 | 3 | 2 | Battle Tempo | passive-hero | `Rect2i(128, 192, 64, 64)` |
| 15 | 3 | 3 | Swift Souls | passive-hero | `Rect2i(192, 192, 64, 64)` |
| 16 | 4 | 0 | Extended Reach | passive-hero | `Rect2i(0, 256, 64, 64)` |
| 17 | 4 | 1 | Arcane Mastery | passive-hero | `Rect2i(64, 256, 64, 64)` |
| 18 | 4 | 2 | Soul Growth | passive-hero | `Rect2i(128, 256, 64, 64)` |
| 19 | 4 | 3 | Iron Will | passive-hero | `Rect2i(192, 256, 64, 64)` |
| 20 | 5 | 0 | Vanguard | passive-hero | `Rect2i(0, 320, 64, 64)` |
| 21 | 5 | 1 | Marksman's Focus | passive-hero | `Rect2i(64, 320, 64, 64)` |
| 22 | 5 | 2 | Sacred Devotion | passive-hero | `Rect2i(128, 320, 64, 64)` |
| 23 | 5 | 3 | Giant Slayer | passive-hero | `Rect2i(192, 320, 64, 64)` |
| 24 | 6 | 0 | Fortification | passive-tower | `Rect2i(0, 384, 64, 64)` |
| 25 | 6 | 1 | Tower Might | passive-tower | `Rect2i(64, 384, 64, 64)` |
| 26 | 6 | 2 | Rapid Fire | passive-tower | `Rect2i(128, 384, 64, 64)` |
| 27 | 6 | 3 | Watchtower | passive-tower | `Rect2i(192, 384, 64, 64)` |
| 28 | 7 | 0 | Reinforced Walls | passive-tower | `Rect2i(0, 448, 64, 64)` |
| 29 | 7 | 1 | Sacred Repairs | passive-tower | `Rect2i(64, 448, 64, 64)` |
| 30 | 7 | 2 | Time Distortion | active-offensive | `Rect2i(128, 448, 64, 64)` |
| 31 | 7 | 3 | Vazio | — | `Rect2i(192, 448, 64, 64)` |

## Integração Godot

Usar uma única textura compartilhada e uma `AtlasTexture` por ilustração, com região exata de 64 × 64. Fórmula: `x = (frame % 4) * 64`, `y = floor(frame / 4) * 64`. Ativar `filter_clip` na AtlasTexture e usar o shader de pixel art da carta, que preserva a nitidez e suaviza transições de subpixel durante o movimento. Não usar recorte automático da área opaca, margem adicional, rotação, reordenação ou duplicação do PNG. Vincular as chaves de asset aos IDs reais do catálogo de cartas (não inferir IDs internos a partir dos nomes traduzidos). Freeze e Black Hole substituem as cartas anteriores; mapear chaves aos IDs efetivamente usados no runtime. Resolver o caminho real do asset no projeto Godot antes de integrar; este documento não presume que o PNG foi importado no runtime.

As 14 cartas de recrutamento e os 3 Soul Contracts não pertencem ao atlas; preservar seus assets próprios. World Events não são cartas. Nunca usar frames vazios como cartas. Validar visualmente os 31 mapeamentos na UI, especialmente transições de linha (3/4, 15/16, 23/24, 27/28). Não alterar catálogo de ícones legados nem regras de combate por consequência.


[Card Showroom](cards/index.html) · [Catálogo bilíngue](cards/catalog.md) · [Dados do showroom](cards/catalog.json).

## Revisão ofensiva — 15/12/2026

Frames 2 e 5 reservados às cartas Fire Tornado e Skeleton Army, substitutas de Inferno e Arrow Rain. PNG não alterado: as duas ilustrações anteriores permanecem provisórias até a entrega das novas artes. O hash e as demais regiões permanecem iguais.

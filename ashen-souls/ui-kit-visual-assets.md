# Ashen Souls — UI Kit Visual Assets 1.0

13/12/2026 — Categoria 05 do roadmap visual. Assets enviados pelo desenvolvedor no ZIP `Botoes, Slots e Ornamentos.zip`. Complementa [Sanctuary UX/UI](sanctuary-ux-ui.md) e [Interface Lab](ui-demo/index.html). Registro artístico, não implementação.

## Inventário real

| PNG / Aseprite | Canvas | Quantidade | Recortes propostos (sem escala) |
|---|---|---:|---|
| botoes | 160×96 | 6 | 48×48, x=3,55,107; y=0,48 |
| slots-Sheet | 512×64 | 4 | 128×64, x=0,128,256,384 |
| Ornaments | 384×55 | 4 | 96×55, x=0,96,192,288 |

ZIP íntegro. PNGs RGBA, alfa exclusivamente 0/255. Aseprite: cabeçalhos válidos, 32 bits, um frame por arquivo, dimensões iguais ao PNG correspondente. Não foi verificada equivalência pixel a pixel entre Aseprite e exportação. Recortes preservam todos os pixels visíveis, sem redimensionamento. Molduras têm largura visível de 66–68 px; não cortar para 64×64. Ornamentos não seguem grid de 32×32. Grid de produção efetivo substitui proposta anterior de 15 botões. Não presumir margem de 9-slice de 8 ou 12 px antes de validar cada textura.

## Mapeamento semântico proposto (ordem de leitura)

| ID | Descrição | Uso candidato |
|---|---|---|
| B01 | Vermelho/cobre | Primary Default |
| B02 | Vermelho iluminado | Primary Hover |
| B03 | Vermelho escuro | Primary Pressed |
| B04 | Cinza escuro | Secondary Default |
| B05 | Cinza/dourado | Secondary Hover |
| B06 | Escuro/cobre | Secondary Pressed |
| S01 | Moldura vazada | Slot/seleção |
| S02 | Cinza ornamentada | Painel/carta |
| S03 | Metal/dourado | Recompensa especial |
| S04 | Bronze | Carta/contrato |
| O01 | Canto escalonado | Painel principal |
| O02 | Linhas paralelas | Painel secundário |
| O03 | Triangular | Carta/detalhes |
| O04 | Metal reforçado | Painel especial |

Nomes semânticos são candidatos, não estados ou tiers definitivamente aprovados. Recortes numerados em sprites/buttons/button-01..06.png, sprites/frames/frame-01..04.png e sprites/ornaments/corner-01..04.png.

## Design Tokens

Preservar a direção do protótipo: bg #101011, surface #171718, surface2 #202021, line #4B4948, line2 #74716E, text #F0EEEA, muted #AAA7A4, accent #ED8A43. Common #A6A5A3, Rare #8294AD, Epic #B48DA5. Cores predominantes opacas medidas nos seis botões, em ordem: #622C20, #89282C, #442219, #212125, #363636, #1C1C1C. Não afirmar correspondência exata com HEX planejados. Manter arte original e validar tokens finais do tema com os sprites; não recolorir silenciosamente. Tertiary, Disabled e Focused são pendências de tratamento visual nativo propostas; foco como overlay independente de hover/pressed. Selected distinto de Pressed. Estados não dependem só de cor; textos localizáveis e foco de teclado legível.

## Componentes reutilizáveis e pendências

- Theme Godot, StyleBoxTexture (margens 9-slice a medir) ou StyleBoxFlat para superfícies simples. Testar cantos, bordas, escala e preenchimento em tamanhos variáveis; evitar deformação ou padding transparente excessivo. Molduras com borda de 64 px de altura atingem limites verticais do canvas; não presumir margem externa. Separar ornamento de borda se 9-slice comprometer desenho.
- Reutilizar molduras em painéis, tooltips, diálogos, notificações, slots vazios/equipados/bloqueados, cartas, contratos e revelação de relíquias. Ícones oficiais, texto renderizado em runtime; sem novas mecânicas. Não atribuir automaticamente as quatro molduras a Common/Rare/Epic.
- Abas, campos de busca, sliders, checkboxes, dropdowns, scrollbars, divisores e preenchimentos de barras (HP herói/torre/chefe, skill, Soul Bar e progresso de abertura do baú) com controles nativos. Ornamentos de divisor e extremidade de barra não constam do material entregue; avaliar geometria simples/reuso antes de produzir. Sem verso de cartas obrigatório. Soul Bar sem números de preenchimento/limiar. Registrar HUD de evento, cronômetro e progresso, barras de HP altar/goblin e sombra reutilizável conforme World Events.
- Resolução lógica 1280×720, protótipo 1920×1080 apenas referência; preservar Smooth aprovado. Tamanhos lógicos de botão propostos 32/40/48/56, padding horizontal 12/16/20/24; validar localização, contraste e teclado. Não importar limites, custos, raridade individual ou três etapas ilustrativos.
- Mastery Tree (nós/estados/conexões) pertence à Categoria 07; indicadores espaciais, cursores e feedback de combate à Categoria 06. Nenhuma implementação nesta entrega.

## Arquivos e gate

Pacote local preparado `ashen-souls-ui-kit.zip`: seis originais preservados byte a byte, 14 PNGs individuais, manifest.json (coordenadas XYXY exclusivas, dimensões, bbox, hashes SHA-256), README.md. Integridade ZIP verificada. Publicação binária no repositório pendente; estrutura sugerida `ashen-souls/ui-kit/` com originals/, sprites/, manifest.json e README.md. Não confundir arquivo local com arquivo publicado.

- [x] Recebimento e inventário dos 14 elementos.
- [x] Transparência, dimensões e recortes verificados.
- [x] Documentação e pacote local.
- [ ] Publicação dos binários e manifesto no repositório.
- [ ] Aceite do mapeamento semântico e tokens finais.
- [ ] Teste de 9-slice, estados, componentes nativos e integração em runtime autorizado.

Status: produção gráfica base recebida e organizada, documentação registrada; integração e validação técnica pendentes. Pode avançar artisticamente à Categoria 06 mediante aprovação, preservando pendências. Não antecipar desenvolvimento.

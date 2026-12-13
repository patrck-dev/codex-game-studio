# Ashen Souls — Biomes · Visual Assets 1.0

**13/12/2026 — Categoria 04 do roadmap visual.** Cinco imagens selecionadas pelo desenvolvedor como referência artística aprovada. Complementa [Run Progression](run-progression.md) e [Display & Rendering](display-rendering.md). Não altera regras de combate, progressão, arena ou saves.

## Inventário selecionado

| Depth | Nome de trabalho EN / PT-BR | Arquivo selecionado | PNG original (dimensões) | Identidade visual |
|---|---|---|---|---|
| I | The Forsaken Graveyard / Cemitério Abandonado | Arena das Ruínas Periféricas.webp | 1671×941 | Terra escura, lápide, árvores mortas, ruínas e velas periféricas |
| II | The Fallen Sanctuary / Santuário Caído | Mapa Isométrico de Ruínas em Pixel Art.webp | 1670×941 | Pedra e terra marrom, arcos, estátua religiosa, colunas e ornamentos dourados |
| III | The Withered Hollow / Floresta Definhada | Floresta Corrompida em Pixel Art.webp | 1671×941 | Solo escuro, musgo, árvores retorcidas, raízes, ossadas e focos violetas |
| IV | The Ashen Wasteland / Terras Devastadas | Campo de Batalha Vulcânico em Ruínas.webp | 1670×941 | Solo carbonizado, fissuras alaranjadas, armas, escudos, carro destruído e árvores queimadas |
| V | The Abyssal Realm / Reino Abissal | Mapa de Batalha do Abismo Violeta.webp | 1671×941 | Solo negro-violeta, fissuras magenta, obsidiana, monólitos e ossadas monstruosas |

Mapeamento proposto conforme ordem temática previamente discutida (upload na ordem I, II, V, III, IV). A seleção I substitui a versão de cemitério mais densa; é um campo de ruínas periféricas com motivos funerários. Os nomes são rótulos de trabalho preservados, não novas chaves de localização implementadas.

## Direção artística e técnica

- Decisão do desenvolvedor: uma imagem de fundo completa por profundidade, em vez de tilesets e decoração modular como requisito desta entrega.
- Formato widescreen aproximadamente 16:9; resolução-alvo 1920×1080, não resolução nativa dos arquivos. Não esticar ou redimensionar os masters automaticamente. Validar enquadramento e mapeamento na viewport de referência e nas resoluções suportadas conforme Display & Rendering. Preservar filtragem Smooth aprovada.
- Câmera top-down ortográfica de jogo 2D, com projeção visual dos objetos compatível com os sprites existentes; escala uniforme sem perspectiva convergente. Sem horizonte, céu, paisagem distante ou neblina incorporada.
- Chão preenche toda a tela. Elementos maiores pequenos em relação à arena, dispersos assimetricamente na periferia, sem anel oval/circular obrigatório ou muros contínuos. Pedras baixas, fissuras e vegetação discreta podem integrar o chão central. Área central livre para a torre e combate; contraste moderado para preservar leitura de heróis, inimigos, drops e telegráficos.
- Usar herói de referência de 64 px para validação comparativa **na mesma escala de renderização**; não impor que 64 px de sprite equivalham a 64 px da imagem de fundo. Validar proporções de portas, estátuas, armas e árvores em composição real. Não há medidas de objetos em unidades do mundo aprovadas nesta etapa.
- Todos os elementos pintados são decorativos: não introduzir colisões, dano ambiental, portais interativos, cristais coletáveis ou bloqueios de spawn. World Events, torre, unidades, sombras dinâmicas, indicadores e HUD são independentes. Fissuras e cristais do cenário não são recursos ou áreas de dano.
- Preservar continuidade da arena entre profundidades: após derrota do chefe principal intermediário e resolução das recompensas/escolhas pendentes, transição suave de fundo, paleta, iluminação e áudio conforme Run Progression. Não trocar cena, reposicionar unidades, reiniciar torre, efeitos ou geometria de combate. Crossfade entre dois fundos é uma solução visual proposta, a validar no gate autorizado; evitar cinco camadas permanentes ou efeitos caros desnecessários. Janela de transição permanece proposta de aproximadamente 10 s, a calibrar; não modificar relógios ou regras.
- Validar contraste dos sprites/efeitos, posição da torre, visibilidade de indicadores e áreas de spawn, escala, enquadramento, transição e desempenho em combate completo, sem alterar saves reais.

## Arquivos e integridade

Pacote `ashen-souls-biomes-selected.zip`, 12 arquivos, preparado na conversa. Cinco arquivos enviados em WebP RGB com codificação VP8 com perdas; cinco PNGs RGB das gerações correspondentes recuperados do histórico local. Correspondência verificada por identificação da geração e comparação visual numérica: erro absoluto médio RGB de 0,56–0,65 em escala 0–255 após redução para 160×90; não se afirma igualdade de pixels entre WebP e PNG. PNGs e WebPs preservados byte a byte, sem conversão ou redimensionamento.

Estrutura planejada para publicação:

```
ashen-souls/biomes/
  assets/
    01-the-forsaken-graveyard.png
    02-the-fallen-sanctuary.png
    03-the-withered-hollow.png
    04-the-ashen-wasteland.png
    05-the-abyssal-realm.png
  references/
    (mesmos nomes em .webp)
  manifest.json
  README.md
```

O manifesto inclui dimensões, modo, nomes originais, caminhos, tamanho em bytes e SHA-256 de cada arquivo. O ZIP foi verificado quanto à integridade. Caminhos acima referem-se ao pacote preparado, não à presença confirmada dos binários no GitHub.

## Gate da Categoria 04

- [x] Cinco cenários selecionados pelo desenvolvedor.
- [x] Direção artística, composição, perspectiva e escala de referência registradas.
- [x] PNGs originais recuperados e WebPs de seleção preservados.
- [x] Pacote organizado e manifesto de integridade.
- [ ] Publicar binários, manifesto e README no repositório.
- [ ] Validar dimensões de exibição, escala comparativa, legibilidade, continuidade e desempenho no runtime autorizado.

**Status:** seleção artística aprovada, arquivos organizados e documentação publicada; publicação dos binários e integração/validação em jogo pendentes. Não antecipar implementação. As pendências de publicação das Categorias 02 e 03 permanecem registradas nos respectivos documentos.

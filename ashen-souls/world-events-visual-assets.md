# Ashen Souls — World Events · Visual Assets 1.0

**13/12/2026 — Categoria 02 do roadmap visual.** Os quatro conceitos foram produzidos e o desenvolvedor apresentou versões próprias feitas no PixelLab/Aseprite. Inspeção dos arquivos recebidos realizada; PNGs originais, escala final em arena, integração e aceite técnico pendentes. Este documento complementa [World Events 1.0](world-events.md), não altera suas regras nem autoriza implementação antecipada. [Biblioteca de ícones](icons/index.html) · [Display & Rendering](display-rendering.md).

## Inventário inspecionado

| Evento | Arquivo recebido (preview) | Canvas/grade real | Frames observados | Alfa |
|---|---|---|---|---|
| Cursed Altar | Altar.gif | 128×128 por frame | 4 | Transparência presente |
| Forgotten Treasure | Forgotten Treasure.gif | 128×128 por frame | 4 | Transparência presente |
| Treasure Goblin | Treasure Goblin.gif | 128×128 por frame | 4 | Transparência presente |
| Abyssal Portal | Abyssal Portal2.webp | 256×256, grade 4×2, células inferidas 64×128 | 8 | Transparência presente |

GIFs com quatro frames, 100 ms por frame e loop infinito como configuração do preview, não cadência do jogo. WebP estático, não animação. Medidas verificadas nos arquivos recebidos, não nos PNGs originais. Nos GIFs, a caixa de conteúdo não transparente do primeiro frame tem altura de 119 px (altar), 84 px (baú) e 104 px (goblin, incluindo saco); não confundir canvas com altura visual em arena. Portal: conteúdo de 81–85 px de altura nas células, com alguns pixels tocando as bordas laterais de células; verificar separação e alinhamento no original. As alturas anteriormente propostas de 80/40/48/96 px são referências artísticas não validadas, não exigência de alterar os novos desenhos. Validar escala com herói de referência de 64 px, preservando proporções e pixels.

## Cursed Altar — cursed_altar

- Arte: pedra gótica escura, halo ritual, caveiras, velas, tecidos bordô, energia violeta.
- Frames na ordem observada: intacto/dormente, ativo, invocação intensa, destruído. Estado normal não implica objetivo inativo mecanicamente; eventos iniciam segundo o Director.
- Vincular HP reutilizável (HP 20 no design), aviso pulsante antes de cada spawn, brilho/modulação simples e sombra compartilhada. Aviso de spawn separado da arte; sem raio de interação de 65 px (exclusivo do baú).
- Duração máxima 45 s; até três grupos de três inimigos, intervalo 10 s; timing do primeiro grupo a calibrar. Destruição interrompe spawns e conclui; expiração remove sem sucesso, sem confundir estado destruído com falha. Heróis atacam normalmente. Não adicionar IA de inimigo comum ao altar.

## Forgotten Treasure — forgotten_treasure

- Arte: baú de madeira envelhecida, ferragens, ornamentos dourados, tecido bordô, caveira e luz dourada.
- Frames: fechado, entreaberto, abertura parcial, aberto. Conteúdo dourado simbólico; não representa tipo de recompensa garantida.
- Vincular círculo de interação de raio 65 px (geometria), barra de progresso compartilhada, brilho, sombra e feedback de recompensa. Requisito de 5 s cumulativos com herói recrutado vivo dentro da área; congelar progresso na ausência; não acelerar com vários heróis. Animação de abertura após cumprir o requisito; falha remove sem recompensa.
- Duração máxima 40 s. Não introduzir obstáculos, ataque ao baú, relíquia ou interação manual nova.

## Treasure Goblin — treasure_goblin

- Arte: goblin verde-oliva, capuz bordô, saco grande de moedas; perfil voltado à direita, espelhamento horizontal permitido.
- Frames: idle, corrida, hit, derrotado. Moedas desenhadas são decorativas, não novos drops. Fuga não usa frame de morte nem concede recompensa.
- Vincular barra de HP reutilizável (HP 12 no design), sombra, movimentação procedural leve, reação de hit e feedback de derrota/fuga. MOVE SPD 65 px/s; duração máxima 30 s; não possui ataque. Não aplicar fuga à IA dos comuns. Validar pivot nos pés, variação horizontal do saco e espaço do frame de queda.

## Abyssal Portal — abyssal_portal

- Arte: arco gótico, núcleo escuro e energia violeta/azul. Oito imagens organizadas em duas linhas.
- Sequência proposta para integração (validar visualmente no original): abertura I–II, atividade I–IV, fechamento I–II. Primeiro/último frame muito luminosos; conferir se a transição transmite de fato abrir/fechar, não apenas mudança de intensidade. Testar continuidade do loop 3–6, pivot e bordas sem cortar pixels. O arquivo recebido não comprova um loop funcional.
- Vincular aviso pulsante de spawn compartilhado com altar, brilho/modulação, animação de abertura/loop/fechamento, progresso de inimigos vinculados e sombra se necessária. Portal não destrutível; sem barra de HP de objetivo.
- Duração máxima 45 s. Encerrar por eliminação do grupo completo ou expiração, respeitando cap e cancelamento dos spawns restantes. Quantidades e níveis seguem World Events 1.0.

## Dependências compartilhadas (pendentes de implementação/validação)

| Dependência | Aplicação | Solução proposta |
|---|---|---|
| Área de interação 65 px | Forgotten Treasure | Geometria circular |
| Aviso de spawn | Altar e portal | Círculo pulsante independente do sprite |
| HP de objetivo | Altar e goblin | Barra de HP reutilizável |
| Progresso de abertura | Baú | Barra de progresso reutilizável |
| Brilho mágico | Altar, baú, portal | Modulação/animação leve, sem duplicar efeitos já pintados |
| Sombra | Objetos e goblin; portal se necessário | Sprite genérico reutilizável, evitar sombra duplicada |
| Cronômetro, ícone, objetivo, localização, recompensa, sucesso/falha | Todos | HUD compartilhado; usar ícones existentes, não pausar por notificação |
| Movimento do goblin | Goblin | Animação leve e espelhamento, sem alterar trajetória ou regras |

Todos os relógios obedecem à simulação ativa e congelam em pausa, cartas e mira. Manter Lightweight Enemy System, sem novas mecânicas. Preservar legibilidade com hordas e validar em Hero Lab isolado e posteriormente em partida real.

## Organização e gate de entrega visual

Estrutura **proposta**, ainda não criada para binários: `world-events/assets/<event-id>/` com subpastas `source/` (originais PNG/Aseprite, se disponíveis) e `frames/` (PNG individuais) ou spritesheet PNG quando apropriado; `world-events/references/<event-id>/` para conceitos, não runtime. Nomenclatura em inglês, kebab-case; nomes de arquivo estáveis por estado. Não substituir ativos legados nem integrar automaticamente ao runtime.

- [x] Quatro eventos com conceitos gráficos e versões PixelLab apresentadas.
- [x] Inspeção de canvas, quantidade de frames, transparência dos previews e sequência visual dos GIFs.
- [x] Notas técnicas vinculadas por evento.
- [ ] Arquivar binários originais no repositório: preservar todas as três variantes conceituais do Cursed Altar (v01: apresentação horizontal; v02: grade 2×2 com fundo; v03: grade 2×2 isolada), além das referências dos outros eventos e versão PixelLab. As referências foram agrupadas em ZIP na conversa, não publicadas no GitHub.
- [ ] Receber exportação PNG original do Aseprite/PixelLab em ZIP. Não usar conversão de GIF/WebP como fonte definitiva (possível limitação de paleta/compressão). Preservar cores e transparência.
- [ ] Separar e validar 20 frames previstos, dimensões reais, pixels, alinhamento/pivot, bordas, transparência e sequência; confirmar escala de arena e tempos de animação independentes dos previews.
- [ ] Publicar PNGs e referências aprovados, registrar caminhos definitivos e confirmar aceite da categoria.
- [ ] Integração Godot e validação funcional/desempenho conforme Plano Operacional (fora do escopo de produção visual).

**Status:** criação artística apresentada; documentação registrada; fechamento de arquivos e integração pendentes. Nenhuma mudança nas mecânicas, runtime ou saves.

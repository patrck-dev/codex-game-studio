# Ashen Souls — World Events · Visual Assets 1.1

**13/12/2026 — Categoria 02 do roadmap visual.** Os quatro conceitos foram produzidos e o desenvolvedor apresentou versões próprias feitas no PixelLab/Aseprite. PNG originais e projetos Aseprite recebidos em ZIP e processados sem alteração dos pixels; publicação dos binários, escala final em arena, integração e aceite técnico pendentes. Este documento complementa [World Events 1.0](world-events.md), não altera suas regras nem autoriza implementação antecipada. [Biblioteca de ícones](icons/index.html) · [Display & Rendering](display-rendering.md).

## Inventário final processado

| Evento | PNG original | Grade | Canvas por frame | Frames | Aseprite |
|---|---|---|---|---:|---|
| Cursed Altar | Altar-Sheet.png (512×128) | 4×1 | 128×128 | 4 | 4 frames, 128×128 |
| Forgotten Treasure | Forgotten Treasure-Sheet.png (512×128) | 4×1 | 128×128 | 4 | 4 frames, 128×128 |
| Treasure Goblin | Treasure Goblin-Sheet-Sheet.png (512×128) | 4×1 | 128×128 | 4 | 4 frames, 128×128 |
| Abyssal Portal | Abyssal Portal2.png (256×256) | 4×2 | 64×128 | 8 | 1 frame, 256×256 (folha completa) |

Originais fornecidos em Quatro Eventos.zip, quatro PNGs RGBA e quatro projetos Aseprite com cabeçalhos válidos de 32 bits. Os 20 frames foram recortados por células uniformes, na ordem esquerda-direita, cima-baixo. Todos possuem alfa mínimo 0 e máximo 255; reconstrução de cada folha a partir dos PNGs separados resultou em igualdade integral dos bytes RGBA decodificados com o original. Nenhuma interpolação, alteração de paleta, redimensionamento, centralização automática ou remoção de fundo. Os oito originais foram preservados byte a byte.

O conteúdo do primeiro frame tem altura de 119 px (altar), 84 px (baú), 104 px (goblin incluindo saco) e 85 px (portal). As alturas propostas 80/40/48/96 px permanecem referências não validadas; conferir escala em arena com herói de referência de 64 px. Não confundir canvas com altura visual. Portal: frame 01 tem 3 pixels com alfa não zero na borda direita; frame 04 tem 3 na borda esquerda. Preservados sem correção; verificar se são intencionais e se o alinhamento/loop é adequado. Os demais 18 frames não tocam bordas. O pivot e a cadência de animação em runtime ainda exigem validação; duração do preview GIF não é cadência oficial.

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
- Sequência proposta para integração (validar visualmente em runtime): abertura I–II, atividade I–IV, fechamento I–II. Primeiro/último frame muito luminosos; conferir se a transição transmite de fato abrir/fechar, não apenas mudança de intensidade. Testar continuidade do loop 3–6, pivot e bordas sem cortar pixels. A separação dos oito frames não comprova um loop funcional.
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

Pacote preparado: ashen-souls-world-events-final.zip, com estrutura relativa à raiz do repositório:

- `ashen-souls/world-events/assets/<event-id>/source/spritesheet.png` e `source/project.aseprite`: os originais.
- `ashen-souls/world-events/assets/<event-id>/frames/NN-estado.png`: os 20 frames individuais, numerados em ordem.
- `ashen-souls/world-events/references/concepts/<event-id>/`: seis conceitos históricos, incluindo as três variantes do altar.
- `ashen-souls/world-events/references/pixellab/`: quatro previews anteriores.
- `ashen-souls/world-events/manifest.json`: dimensões, caminhos, ordem, caixas alfa, bordas, SHA-256 dos originais, frames e referências.
- `ashen-souls/world-events/README.md`: instruções de uso.

IDs de pasta: cursed-altar, forgotten-treasure, treasure-goblin, abyssal-portal. Nomes de frames (em ordem): idle/active/summoning/destroyed; closed/unlocking/opening/open; idle/running/hit/defeated; opening-01/opening-02/active-01/active-02/active-03/active-04/closing-01/closing-02. Nomes do portal representam mapeamento proposto, não teste de animação. Não substituir ativos legados nem integrar automaticamente ao runtime.

- [x] Quatro eventos com conceitos e versões PixelLab.
- [x] Notas técnicas vinculadas por evento.
- [x] Receber quatro PNGs originais e quatro projetos Aseprite.
- [x] Separar 20 frames, validar dimensões, alfa, igualdade de pixels e bordas.
- [x] Preparar pacote de 40 arquivos, incluindo 10 referências históricas e todas as três versões conceituais do Cursed Altar.
- [ ] Publicar binários, manifesto e README no repositório. Pacote organizado disponível na conversa; caminhos acima são planejados para publicação, não comprovação de presença no GitHub.
- [ ] Validar escala, pivot, transições e loop do portal e tempos em runtime; confirmar aceite final.
- [ ] Integração Godot e validação funcional/desempenho conforme Plano Operacional (fora do escopo de produção visual).

**Status:** produção e processamento concluídos; documentação atualizada; publicação dos binários e validação em jogo pendentes. Nenhuma mudança nas mecânicas, runtime ou saves.


## P10.2 — Integração visual autorizada (13/12/2026)

P10.1 aceita funcionalmente com marcadores provisórios. Integrar sprites dos quatro eventos efetivamente disponíveis no playtest isolado conforme inventário, sem presumir publicação/disponibilidade no checkout. Alturas visuais de referência 80/40/48/96 px ajustáveis em runtime, sem editar originais. Validar pivô, estados, legibilidade, transições e loop; apresentação respeita pausa, não comanda recompensa nem altera colisões. Ausências: registrar por evento/arquivo e manter fallback provisório, sem criar arte ou declarar conclusão visual. Critérios em [World Events §12](world-events.md). Sem publicação de binários pelo Codex ou migração real.


## P10.2 — Resultado parcial da integração visual (13/12/2026)

Conforme resumo do Codex, os quatro ícones oficiais foram integrados ao HUD e às cartas. As quatro folhas de animação oficiais (Cursed Altar, Forgotten Treasure, Treasure Goblin e Abyssal Portal) permanecem indisponíveis no runtime; os objetivos usam marcadores provisórios, verificados EN/PT-BR. Não confundir produção gráfica já documentada com integração concluída. Pendências: disponibilizar PNG oficiais/frames no projeto, aplicar estados/loop, escala/pivot e validar em arena preservando pixels e geometrias de combate; nenhuma necessidade de recriar arte. Aceite funcional da P10 não implica aceite visual. Não publicar binários inexistentes ou ativar produção/migração real.


## Aceite funcional da P10 — pendência visual mantida (13/12/2026)

O desenvolvedor aprovou funcionalmente P10.2/P10, mantendo explícita a pendência das quatro folhas de animação indisponíveis. A integração posterior deve ser intervenção visual separada mediante disponibilidade dos arquivos oficiais, preservando mecânicas, geometrias e pixels. Não bloquear P11 nem registrar conclusão visual. Quatro ícones já integrados conforme resumo.


## P13.2 — Estado dos assets de eventos (13/12/2026)

Conforme resumo do Codex, quatro ícones de eventos reutilizados na interface da jornada consolidada; os quatro spritesheets definitivos permanecem pendentes. A [biblioteca visual](visual-assets/index.html) apresenta prévias dos eventos, não comprova disponibilidade dos originais para produção. Marcadores funcionais mantidos em arena. Recomendar integração e validação visual na P13.4 se os arquivos oficiais estiverem disponíveis; sem modificar regras, gerar arte ou declarar integração concluída. P13.2 aguarda aceite.


## P13.4 — Pendência de spritesheets definitivos (13/12/2026)

Conforme resumo do Codex, os quatro spritesheets definitivos de Cursed Altar, Forgotten Treasure, Treasure Goblin e Abyssal Portal não estavam disponíveis nos caminhos oficiais consultados. Marcadores provisórios foram preservados; fluxo integrado de evento validado no playtest acelerado EN. A pendência visual permanece explícita, sem recomendar nova busca redundante ou uso de previews como originais. Integração futura somente com arquivos definitivos disponíveis e autorização correspondente, preservando pixels, geometria, pivôs, estados e mecânicas. Parecer favorável ao aceite funcional P13.4/P13; aguarda aceite do desenvolvedor. Sem migração real.

# Ashen Souls — Permanent Progression Visual Assets 1.0

**13/12/2026 — Categoria 07 do roadmap visual.** Produção gráfica concluída pelo desenvolvedor. Complementa [Global Mastery Tree](mastery-tree.md), [Hero Soul Mastery](hero-soul-mastery.md), [Bestiary](bestiary-system.md) e [UI Kit](ui-kit-visual-assets.md). Registro artístico, não implementação.

## Inventário verificado

| ZIP | PNGs | Aseprite | Elementos |
|---|---|---|---:|
| Mastery Nodes.zip | Mastery Nodes.png, 192×64 | 192×64, 1 frame | 3 |
| Arcane Background.zip | Arcane Background.png, 256×256 | 256×256, 1 frame | 1 |
| Soul Emblems.zip | Soul Emblems-Sheet.png, 512×64; Soul Emblems1–4.png, 128×64 cada | 128×64, 4 frames | 4 |
| Bestiary Mastery Emblem.zip | Bestiary Mastery Emblem1–64.png, 32×32 cada | 32×32, 64 frames | 64 |

Total 72 elementos gráficos candidatos (não 72 funcionalidades), 71 PNGs e 4 fontes Aseprite. CRC dos quatro ZIPs íntegro; PNGs RGBA com alfa mínimo 0 e máximo 255; cabeçalhos Aseprite válidos, profundidade 32 bits. As quatro células de 128×64 do Soul Emblems-Sheet correspondem pixel a pixel aos quatro PNGs individuais; os 64 PNGs do Bestiary são distintos por conteúdo de pixels. Não foi comparado o conteúdo interno de cada frame Aseprite com sua exportação PNG. Não reprocessar ou reduzir os originais.

## Mastery Tree

- Mastery Nodes: grid 3×1, células 64×64, ordem esquerda-direita: raiz Sanctuary dourada ornamentada, nó comum prateado simples, nó regional prateado ornamentado. Interiores vazados. Recortes sugeridos x=0,64,128; y=0; 64×64. Bboxes locais de alfa (XYXY exclusivos): (0,1,62,63), (4,2,61,60), (2,1,64,63). A primeira/terceira molduras chegam às bordas das células; validar vazamento de atlas, padding e alinhamento sem cortar a arte. Não impor transparência adicional por edição automática.
- Ícones oficiais de 32×32 sobrepostos separadamente. Validar encaixe real dos ícones quadrados na abertura em losango; reduzir escala de apresentação ou ajustar layout se necessário. Nenhum novo efeito ou compra.
- Raiz gratuita; moldura regional pode identificar agrupamento estrutural, não cria nó comprável. 42 compras lógicas em seis regiões (Economy, Tower, Heroes, Tactics, Roguelike, Relics); representação agrupada por cadeia é opção visual, não topologia final.
- Arcane Background: diagrama circular monocromático de círculos concêntricos, polígonos, marcas e geometria radial, 256×256. Usar como decoração isolada atrás da árvore, opacidade proposta 5–10%, ajustável. Não confundir linhas ornamentais com conexões; reduzir/ocultar se comprometer leitura.
- Conexões nativas, nenhuma cruzando outra ou atravessando nó, inclusive topologia completa oculta. Pan/zoom ancorado, posição estável. Nós não revelados ocultos. Disponível, adquirido, sem saldo e pré-requisito revelado distinguíveis sem depender apenas de cor. Seleção/foco independente da compra. Reutilizar ícones de confirmação, cadeado e painel do UI Kit. Tokens propostos: disponível #A6A5A3, selecionado #FFC087, adquirido #ED8A43, bloqueado #535353. Cores de região e mapeamento individual de ícones a validar.

## Hero Soul Mastery

Soul Emblems: quatro alternativas de medalhão espiritual, primeira cinza/adormecida, demais douradas com intensidade crescente. O arquivo fonte contém quatro frames, mas a recomendação de apresentação é selecionar variantes estáticas para os dois estados de classe; não criar quatro estados ou animação obrigatória. Preservar as células reais 128×64 (arte centralizada, última variante ocupa 70 px de largura); não recortar automaticamente para 64×64. Candidatos 02–04 para Awakened Soul; escolher um na integração. Não confundir emblema de estado da classe com moeda Hero Souls ou aura temporária do nível 5. Reutilizar slots, ícones de atributos/skills e texto romano I–V renderizado no jogo. 70 melhorias, cinco por classe, sem novos gates. Silhueta para classe não descoberta conforme especificação, sem revelar detalhes indevidos.

## Bestiary

64 alternativas de selo dourado com motivo de caveira, marcas de conclusão e variações de moldura. Exportações 32×32, numeradas 1–64; preservar todas. O Aseprite possui 64 frames, mas não presumir sequência animada. Recomenda-se selecionar um selo padrão estático de maestria concluída, sem atribuir selos exclusivos por espécie ou criar novos tiers. Usar somente para maestria dos 30 comuns, 5.000 eliminações por espécie como baseline configurável. Chefes: descoberta e contagem inicialmente, sem passivas nem selo de maestria não especificada. Undiscovered por silhueta, Discovered por sprite oficial, Mastered por selo; progresso e passiva em UI nativa com ícones existentes. Reutilizar classificação por caveiras e Demon Lord; notificações nos resultados.

## Arquivamento e gate

Fontes recebidas: quatro ZIPs acima, preservados localmente na conversa. Estrutura sugerida para publicação futura: ashen-souls/permanent-progression/ com originals/, mastery-nodes/, arcane-background/, soul-emblems/, bestiary-emblems/ e manifest.json. Nenhum binário foi publicado nesta revisão documental. Não alterar o runtime, saves, mecânicas, topologia ou catálogo de efeitos.

- [x] Recebimento dos quatro grupos de assets.
- [x] Inventário, integridade, dimensões e transparência verificados.
- [x] Reutilização e notas de implementação documentadas.
- [ ] Publicação dos binários, recortes e manifesto.
- [ ] Seleção das variantes definitivas de alma desperta e selo de maestria.
- [ ] Validação de encaixe dos ícones, estados, contraste, conexões e UI em runtime autorizado.

**Status:** produção gráfica da Categoria 07 concluída; arquivamento e integração pendentes. Próxima categoria: 08 — Torre central, somente mediante autorização do desenvolvedor.

# Ashen Souls — Central Tower Visual Assets 1.0

**13/12/2026 — Categoria 08 do roadmap visual.** Material entregue pelo desenvolvedor, com registro de produção artística, sem alteração de mecânicas ou runtime. Referências: [Run Progression](run-progression.md), [Mastery Tree](mastery-tree.md), [Combat Indicators](combat-indicators-visual-assets.md), [Biomes](biomes-visual-assets.md).

## Inventário verificado

| Origem | PNG | Canvas | Organização visual |
|---|---|---|---|
| Tower.zip | Tower Condition States.png | 256×256 | 2×2, quatro estados, células 128×128 |
| Tower.zip | Tower Idle.png | 256×256 | 2×2, quatro frames de torre com chama azul |
| Tower.zip | Tower Attack.png | 256×256 | 2×2, quatro frames de efeito dourado isolado |
| Tower.zip | Tower Platform.png | 256×256 | Uma plataforma octogonal |
| Ambient Flames.zip | Ambient Flames1.png a Ambient Flames4.png | 128×32 cada | 4×1, quatro frames de 32×32 por variante |

Oito PNGs RGBA, alfa mínimo 0 e máximo 255; CRC dos dois ZIPs íntegro. Dois fontes Aseprite: Tower Platform.aseprite (256×256, cinco frames, 32 bits) e Ambient Flames.aseprite (128×32, quatro frames, 32 bits), cabeçalhos válidos. Não foi conferida a correspondência interna de cada frame Aseprite com as exportações. Não pressupor que haja um fonte Aseprite separado por PNG da torre. Total de 29 células gráficas (4 estados + 4 idle + 4 attack + 1 plataforma + 16 flames), não 29 funcionalidades. Preservar originais sem redimensionamento.

## Identidade e conservação

Arquitetura de torre medieval de pedra escura, base própria, porta, estandartes e chama espiritual ciano/turquesa no topo. Ordem dos estados no grid, leitura esquerda-direita e cima-baixo: Normal (intacta, chama intensa), Damaged (rachaduras e fragmentos, chama reduzida), Critical (danos extensos, chama enfraquecida), Destroyed (escombros, sem chama). Preservar identidade e proporções da torre existente; comparar com sprite do runtime antes de substituir. Limiares de apresentação propostos: Normal >75% HP; Damaged >35% até 75%; Critical >0% até 35%; Destroyed HP=0. Sem alteração de HP ou regras; atualizar com cura enquanto viva. Não criar estados de evolução arquitetônica por maestria.

## Animações e efeitos

| Efeito | Frames | Tempo por frame proposto | Duração | Loop |
|---|---:|---:|---:|---|
| Tower Idle | 4 | 150 ms | 0,6 s | Sim |
| Tower Attack | 4 | 100 ms | 0,4 s | Não |
| Ambient Flames (cada variante) | 4 | 150 ms | 0,6 s | Sim |

Tower Idle já contém a estrutura inteira em cada célula, não somente a chama. Validar estabilidade de pixels/pivô e continuidade do loop; não presumir identidade pixel a pixel da estrutura. Não sobrepor uma torre inteira animada à torre estática. Para estados danificados, manter sprite estático correspondente ou separar a chama em camada independente após validação; não exibir idle intacto sobre Damaged/Critical. Paleta de referência da chama proposta anteriormente: #B9FFF5, #64F4E8, #28D9D0, #159A9C, #185E65; preservar cores reais dos PNGs, sem recolorir automaticamente. Attack é efeito isolado de concentração, clarão dourado e dissipação. Sincronizar emissão com ataque lógico existente; não introduzir carga, dano em área, atraso, reset ou mudança de cadência. Ambient Flames: quatro alternativas de chama quente (laranja/âmbar/marfim), cada PNG é um loop separado, não uma sequência única de 16 frames. Reutilizar em objetos somente quando aplicável; evitar luzes dinâmicas individuais e duplicação com chamas já desenhadas nos cenários.

## Plataforma e integração

Tower Platform: plataforma baixa octogonal de pedra neutra, independente, canvas real 256×256 (não 128×128 proposto). Uso opcional, validar proporção com base já existente da torre e cinco biomas. Não criar colisões, elevar posição lógica ou reduzir área de combate. Sombra Universal reutilizável se necessária, sem duplicar sombra existente. Tower Hit por modulação breve; Tower Healing por efeito compatível existente; Ashes Absorption por movimentação/dissipação do recurso conforme regra autorizada. HP via UI Kit e alcance via geometria real. Preservar legado de cristais até gate de substituição autorizado. Sem alterações no runtime nesta revisão.

## Pendências e gate

Não foi entregue spritesheet separado de Tower Destruction. O estado Destroyed está presente e pode ser usado diretamente com dissipação/poeira leve proposta, sem exigir novo desenho. Animação de colapso dedicada fica opcional, sujeita à decisão do desenvolvedor; não afirmar que foi produzida. A derrota lógica não pode depender da duração da animação. A torre mantém HP/estado durante as cinco profundidades; não restaurar automaticamente na transição. Respeitar cura aprovada, alcance, cadência e maestrias de atributos. Validar pivôs, alinhamento, leitura, transições de HP, emissão e performance em runtime autorizado.

- [x] Estados de conservação, Idle, Attack, Platform e quatro variantes Ambient Flames recebidos.
- [x] Inventário, integridade ZIP, dimensões e transparência conferidos.
- [x] Direção visual e notas de integração registradas.
- [ ] Publicar binários, recortes e manifesto; preservar fontes.
- [ ] Validar correspondência das fontes, encaixe, loop, timing e seleção de variantes em jogo.
- [ ] Decidir se o colapso animado dedicado é necessário ou se Destroyed + efeito nativo é suficiente.

**Status:** produção gráfica base da Categoria 08 recebida e documentada; fechamento artístico recomendado sem colapso exclusivo, sujeito ao aceite. Arquivamento e integração pendentes. Próxima categoria: 09 — Identidade visual e apresentação, mediante autorização.

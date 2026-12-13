# Ashen Souls — Visual Asset Catalogue 1.0

13/12/2026 · Índice central do acervo artístico e comercial. Este documento organiza a documentação especializada existente, sem substituir especificações de gameplay ou declarar integração no runtime. O [Plano Operacional](operational-development-plan.md) continua sendo a autoridade de desenvolvimento.

**Navegação:** [Galeria central](visual-assets/index.html) · [Master GDD](index.html) · [Protótipo UI](ui-demo/index.html) · [Roadmap técnico](roadmap/index.html).

## Hierarquia de fontes

- Master GDD: decisões gerais de produto e direção artística.
- Este catálogo: classificação, localização, dependências e estado dos assets.
- Documentos especializados abaixo: dimensões, grades, frames, parâmetros propostos e critérios de aceite.
- PNG/Aseprite originais: fonte de arte; recortes e exports são derivados. Não substituir originais.
- Hero Lab e jogo real: implementação e validação técnica, não inferidas das galerias.
- GitHub: fonte versionada; Vercel: apresentação da mesma estrutura. Caminhos propostos só se tornam links de imagens válidos após publicação dos binários.

## 0. Acervo-base já existente no GitHub

| Grupo | Fonte | Galeria |
|---|---|---|
| 14 classes | [Hero Animations](hero-animations.md), [ataques](hero-basic-attacks.html), [skills](hero-skills.html) | [Heróis](heroes/index.html) |
| 30 inimigos comuns e 8 chefes regulares | [Enemy Catalog](enemy-catalog.md), [Boss System](boss-system.md) | [Bestiário](mobs/index.html) |
| VFX de combate | Biblioteca de spritesheets, galeria e referência visual; mapeamento final por ataque/skill a validar | [VFX](vfx/index.html), [Hero Combat VFX Lab](hero-vfx/index.html) |
| 142 registros de ícones no manifesto atual | [manifest.json](icons/manifest.json) | [Icons](icons/index.html) |

Contagens referem-se ao inventário do repositório consultado, não ao número de recursos integrados. Demon Lord não consta como chefe regular entregue e depende de P14. Não remover sprites, duplicatas suspeitas ou arquivos legados sem análise específica.

## 1. Roadmap artístico — categorias 01–10

| Categoria | Inventário e especificação | Pasta existente ou proposta | Estado de entrega |
|---|---|---|---|
| 01 — Ícones complementares | [Icons](icons/index.html), [manifesto](icons/manifest.json) | `icons/` | Catálogo publicado; confrontar entrega complementar antes de alterar manifesto |
| 02 — World Events | [World Events Visual Assets](world-events-visual-assets.md) — quatro eventos, 20 frames | `world-events/` | Pacote local processado; publicação binária pendente |
| 03 — Recursos e recompensas | [Resources & Rewards](resources-rewards-visual-assets.md) — seis recursos/contratos, quatro estados do baú | `resources-rewards/` | Pacote local processado; publicação pendente |
| 04 — Biomas | [Biomes](biomes-visual-assets.md) — cinco profundidades, cinco PNGs e WebPs de referência selecionados | `biomes/` | Seleção registrada; publicação e integração pendentes |
| 05 — UI Kit | [UI Kit](ui-kit-visual-assets.md) — seis botões, quatro molduras, quatro ornamentos; [UX/UI](sanctuary-ux-ui.md) | `ui-kit/`, `design-system/` | Pacote local, Design System 0.1 provisório; publicação pendente |
| 06 — Indicadores e progressão visual | [Combat Indicators](combat-indicators-visual-assets.md), [Hero Progression VFX](hero-progression-visual-assets.md) — quatro efeitos, quatro cursores, sombras e seleção | `combat-indicators/` | Originais recebidos; seleção/recortes/timing/hotspots finais pendentes |
| 07 — Progressão permanente | [Permanent Progression](permanent-progression-visual-assets.md) — Mastery Nodes, Arcane Background, Soul Emblems, 64 variantes de selo Bestiary | `permanent-progression/` | Originais recebidos; seleção e integração pendentes |
| 08 — Torre central | [Central Tower](tower-visual-assets.md) — quatro estados, Idle, Attack, plataforma e quatro variantes Ambient Flames | `tower/` | Originais recebidos; colapso dedicado opcional, não produzido |
| 09 — Identidade e apresentação | Seção 2 deste catálogo | `visual-assets/presentation/` | Arte-base produzida; seleção, exportação e integração pendentes |
| 10 — Assets comerciais | Seção 3 deste catálogo | `visual-assets/steam/` | Arte-base parcial; exports, capturas e vídeo pendentes |

As pastas das categorias 02–10 acima são a estrutura de entrega proposta, exceto quando verificadas no repositório. Não confundir pacote preparado com commit de binários. Os documentos históricos continuam válidos para as respectivas especificações.

## 2. Categoria 09 — Identidade visual e apresentação

Direção **Sacred Decay**: decadência sagrada, arquitetura medieval gótica, cinzas, renascimento e resistência. Referências selecionadas: Elden Ring (tipografia), Shadow of the Erdtree (atmosfera), Dark Souls: Bonfire (simbolismo), Blasphemous (arquitetura) e Wounds of Eventide (arte narrativa). Referências são inspiração, não assets de distribuição.

Tokens: Obsidian #101011, Charcoal #171718, Ashen Stone #29292B, Weathered Stone #4B4948, Cold Ash #77736F, Ancient Ivory #D4D0C8; brasa primária #ED8A43, Deep Ember #A94D28, Burnt Crimson #652720, Ember Light #FFC087; Ancient Gold #AD8950, Soul Gold #E8C477, Sacred Light #FFF5D6; Deep Spirit #185E65, Spirit Edge #159A9C, Soul Flame #28D9D0, Spirit Light #B9FFF5. Brasa para ações e seleção; turquesa identifica energia espiritual, especialmente a torre. Não substituir silenciosamente tokens funcionais aprovados; Design System 0.1 ainda requer aceite e publicação binária.

Caminhos abaixo relativos a `visual-assets/presentation/`. Dimensões são as reais dos arquivos de origem, não o tamanho desejado nos prompts.

| Grupo | Asset / arquivo | Dimensão real | Uso e estado |
|---|---|---|---|
| Brand | `brand/wordmark.png` | 1536×1024 RGBA | Wordmark isolado; preservar tipografia |
| Brand | `brand/symbol.png`, `brand/symbol-alternative.png` | 1254×1254 RGBA cada | Emblema Last Ember; variante preservada, escolha final a confirmar |
| Brand | `brand/executable-icon-source.png` | 1265×1243 RGBA | Fonte do ícone compacto; exports em Steam |
| Brand | `brand/key-art.png` | 1672×941 | The Last Sanctuary, seis heróis e torre; sem texto |
| Menu | `menus/main-menu-01.png`, `menus/main-menu-02.png` | 1672×941 cada | The Last Ember; duas alternativas, área escura à esquerda; escolha final pendente |
| Santuário | `menus/sanctuary-sacred-refuge.png`, `menus/sanctuary-ancient-knowledge.png` | 1672×941 cada | Catedral preservada / biblioteca ritual; variantes sem personagens ou UI |
| Resultado | `results/victory.png` | 1672×941 | Torre de pé, chama turquesa, luz dourada |
| Resultado | `results/defeat.png` | 1672×941 | Torre danificada/colapsada, chama apagada, atmosfera fria; avaliar leitura de destruição |
| Loading | `loading/the-descent.png` | 1672×941 | Entrada em arena, portal gótico |
| Loading | `loading/the-awakening.png` | 1672×941 | Reencarnação simbólica, armadura vazia |
| Loading | `loading/forgotten-knowledge.png` | 1672×941 | Santuário, grimório e conhecimento |
| Loading | `loading/the-eternal-ember.png` | 1672×941 | Carregamento genérico, brasa |
| Loading | `loading/indicator-source.png` | 1774×887 RGBA | Fonte de 8 células; alvo 256×128, 4×2 de 64×64, 12 FPS propostos; recorte/alinhamento/loop pendentes |
| Loading | `loading/splash-screen.png` | 1920×1080 | Composição original de logo e símbolo sobre Obsidian |

Backgrounds: meta de exportação 1920×1080, master 3840×2160 se necessário; nenhuma origem 1672×941 é 4K nativa. Não declarar alta resolução por mera ampliação. Menu e resultados: interface em camada independente, área esquerda calma. Santuário: interface independente. Textos via localização. Vitória = Demon Lord derrotado com torre viva; derrota = torre destruída (precedência em simultaneidade). Ilustrações genéricas não determinam bioma ou grupo real. Loading somente quando necessário; nenhuma interrupção entre profundidades contínuas, nenhum atraso artificial. Progresso real quando mensurável. Splash e animações dependem de implementação autorizada.

## 3. Categoria 10 — Steam

Arte e marca de referência: fontes acima. O nome de um arquivo gerado ou um prompt não prova conformidade dimensional. Caminhos relativos a `visual-assets/steam/`.

| Asset | Requisito de trabalho | Fonte/arquivo | Estado |
|---|---|---|---|
| Header Capsule | 920×430 | `sources/header-capsule.png` (1832×858); derivável de Library Header existente | Preparar export nomeado |
| Small Capsule | 462×174 | `sources/small-capsule.png` (2046×769) | Export/legibilidade miniatura pendentes |
| Main Capsule | 1232×706 | `sources/main-capsule.png` (1657×949) | Export pendente |
| Vertical Capsule | 748×896 | Composição vertical derivada da Library Capsule | Reenquadrar e exportar |
| Library Capsule | 600×900 | `sources/library-capsule.png` (1024×1536) | Export pendente |
| Library Hero | 3840×1240 | `sources/library-hero.png` (2172×724) | Proporção, safe area e export pendentes; sem texto |
| Library Logo | 1280 de largura e/ou 720 de altura | `exports/steam-library-logo.png` (1280×328 RGBA) | Dimensão medida; sem aceite Steam |
| Library Header | 920×430 | `exports/steam-library-header.png` | Dimensão medida; sem aceite Steam |
| Shortcut Icon | 256×256 ou 512×512 | `exports/steam-shortcut-icon.png`, `exports/steam-shortcut-icon.ico` | PNG 256×256; validar ICO no Windows |
| App Icon | 184×184 JPG | `exports/steam-app-icon.jpg` | Dimensão medida; sem aceite Steam |
| Store Page Background | 1438×810 (opcional) | `sources/store-page-background.png` (1672×941) | Export e leitura da página pendentes |
| Bundle Header | 707×232 (condicional) | Sem export designado | Pendente se houver bundle |
| Event Cover | 800×450 | Sem export designado | Pendente para eventos |
| Event Header | 1920×622 | Derivável de panorama | Pendente |
| Screenshots | ≥5, 1920×1080 ou superior, 16:9 | Capturas reais da Godot | Após integração |
| Trailer | 1920×1080 recomendado | Gravação do jogo real | Após integração |

As gerações adicionais `sources/commercial-12-unassigned.png` (1774×887, sem título) e `sources/commercial-13-unassigned.png` (1672×941, sem título) foram produzidas na sequência comercial, mas não correspondem automaticamente aos formatos Bundle Header e Event Cover solicitados. Preservar como alternativas, sem marcar formatos como concluídos. O Event Header também não possui export final. Usar logotipo original sobreposto e validar legibilidade; não inserir slogans, descontos, avaliações ou prêmios nas cápsulas. Confirmar requisitos no Steamworks antes do envio, inclusive Content Survey para conteúdo gerado por IA.

Referências oficiais: [Graphical Assets](https://partner.steamgames.com/doc/store/assets), [Store](https://partner.steamgames.com/doc/store/assets/standard), [Library](https://partner.steamgames.com/doc/store/assets/libraryassets), [Icons](https://partner.steamgames.com/doc/store/assets/community), [Events](https://partner.steamgames.com/doc/store/assets/eventassets), [Rules](https://partner.steamgames.com/doc/store/assets/rules).

## 4. Convenções e gate

Manter documentos especializados, galerias existentes e nomes originais. Novas fontes e exports com caminhos estáveis; variantes não são funcionalidades. `visual-assets/asset-files.json` é manifesto físico do pacote local, com origem, dimensões, bytes e SHA-256, disponível após upload do pacote. Não sobrescrever arquivos remotos sem comparação. Não converter fontes com perdas. Documentar fonte, tipo, frames, timing/loop propostos, estado artístico e estado de integração separadamente; o manifesto físico não substitui semântica dos documentos.

**Pendências:** publicação binária do pacote complementar e do Design System 0.1, seleção de variantes, recortes/pivôs/alpha e exports finais, associação dos VFX ao catálogo de heróis, Demon Lord, áudio, integração e QA. Não alterar o roadmap técnico, saves, cenas, mecânicas ou autorizações. P13/P14 continuam com gates oficiais. Produzido não é integrado, e exportado não é aprovado pela Steam.

Registro desta revisão: consulta às pastas e documentos do GitHub e aos materiais acessíveis na conversa. Nenhum link externo de pasta adicional foi fornecido; não se afirma que o inventário represente arquivos externos não acessíveis. A publicação Vercel depende do deploy do repositório e da presença dos binários; verificar após upload.

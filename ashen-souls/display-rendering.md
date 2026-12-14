# Ashen Souls — Display & Rendering System 1.0

**Data:** 11/12/2026 · **Status:** especificação definida para implementação; configuração técnica e resultados em validação no jogo. Não implica implementação concluída.

## 1. Renderização e câmera

- Manter sprites e spritesheets na resolução artística original (referência de 64×64 px por frame de personagem). Não reexportar em 2×/4×.
- Resolução lógica de referência: 1280×720; câmera fixa durante a batalha, zoom base 1×. A resolução física da janela não altera a resolução lógica nem o zoom arbitrariamente.
- Configuração inicial Godot 4: `canvas_items`, aspect `expand`, stretch scale 1.0, scale mode `fractional`; renderização na resolução de destino.
- Filtragem 2D padrão: Linear (Smooth), fixa em todo o projeto, incluindo sprites do mundo, interface, ícones e efeitos que utilizem texturas 2D. Manter assets originais em 1×. Decisão visual aprovada em 11/12/2026 após comparação com Nearest e teste de assets 2× (sem ganho visual relevante). Permitir movimento subpixel. Pixel snap de transforms e vertices inicialmente desativado. Não introduzir shaders de filtragem/escalonamento; preservar VFX existentes.
- Em qualquer resolução 16:9, manter exatamente o mesmo enquadramento e proporções. Ex.: frame de 64 px ocupa 64 px em 720p, 96 px em 1080p, 128 px em 1440p e 192 px em 4K, sem escalas adicionais.
- Em outras proporções, expandir a área visível mantendo a escala proporcional, sem esticar elementos nem criar bordas pretas. HUD e menus responsivos, independentes do zoom da câmera de combate.
- Linear suaviza a amostragem de texturas em escalas fracionárias e rotações; aceitar suavização dos contornos e não prometer pixel-perfect. Verificar vazamento de texels entre frames dos atlas; preservar regiões e transparência. Não introduzir mipmaps, MSAA ou shaders de filtragem como parte desta decisão.
- Preservar unidades do mundo, velocidades, colisões, alcances, ataques e balanceamento. Spawn de inimigos completamente fora da área visível real; registrar diferenças no tempo de chegada à torre em ultrawide, sem rebalancear automaticamente. Seleção, arraste e reposicionamento devem converter corretamente as coordenadas de tela para mundo.

## 2. Settings — Display

Acessível pelo menu principal/Santuário e menu de pausa. Reutilizar tema e componentes existentes. Estrutura modular para futuras categorias, sem ampliar o escopo agora.

| Modo | Comportamento |
|---|---|
| Windowed | Janela com bordas e tamanho selecionável, limitado à área útil do monitor. |
| Borderless Fullscreen | Tela cheia sem bordas, resolução atual do monitor; seletor de resolução desabilitado. |
| Fullscreen | Tela cheia exclusiva quando suportada; resolução selecionável somente se a plataforma/engine permitir mudança real do modo de vídeo. Caso contrário, usar e exibir a resolução atual do monitor. |

Usar APIs nativas da Godot. O modo exclusivo por si só não garante troca de resolução física; não simular suporte alterando o zoom ou o viewport lógico.

**Resoluções de janela:** 1280×720, 1600×900, 1920×1080, 2560×1440, 3840×2160, 2560×1080 e 3440×1440. Incluir resolução atual do monitor quando diferente e compatível com o modo. Filtrar opções incompatíveis, considerar o monitor da janela e sincronizar controles com o estado real. Não mudar a resolução do desktop por conta própria.

**Padrão na primeira execução e Restore Defaults:** Borderless Fullscreen na resolução atual do monitor detectado, nunca Full HD fixo.

| Controle | Comportamento |
|---|---|
| Apply | Aplicar sem reiniciar, confirmar em até 15 s; Revert ou timeout restaura configuração anterior. Salvar apenas alterações confirmadas. |
| Restore Defaults | Redetectar monitor, preencher os valores padrão e aguardar Apply. Não afetar progresso. |
| Back | Descartar edições não aplicadas e retornar à tela anterior. |

Centralizar o gerenciamento em SettingsManager ou serviço equivalente existente, persistindo preferências em ConfigFile (user://) ou sistema equivalente, separado do save de progressão. Carregar ao iniciar; valores inválidos/corrompidos/incompatíveis retornam aos padrões. A confirmação deve funcionar também com gameplay pausado. Não disponibilizar seletor de filtragem nas Settings: remover Sharp/Smooth/Automatic e ignorar preferências legadas de filtragem, sem afetar as demais preferências. Linear é padrão fixo, inclusive após Restore Defaults. Não implementar VSync, limite de FPS ou qualidade gráfica nesta entrega.

## 3. Critérios de validação

- Testar as sete resoluções listadas, redimensionamento, maximização, fullscreen e monitores diferentes; verificar enquadramento, proporções, ausência de bordas pretas, legibilidade, HUD, mouse e spawn.
- Verificar primeira execução, aplicação imediata, confirmação, timeout/reversão, Restore Defaults, persistência após reinício e fallback de preferências inválidas. Sem perda de progresso.
- Validar partida real e Hero Lab, incluindo movimentação, animações, efeitos e carga representativa de ~200 inimigos simultâneos. Meta inicial: 60 FPS estáveis em hardware de referência a definir; medir frame time e gargalos antes de otimizar. 500/1000 inimigos são testes de estresse opcionais, não garantias nem requisitos desta entrega.
- Auditar a configuração e scripts locais antes de alterar; remover apenas conflitos com o novo padrão. Registrar resultados e limitações reais. Compilação não comprova funcionamento.

Referências técnicas: [Godot — Multiple resolutions](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html) · [Window](https://docs.godotengine.org/en/stable/classes/class_window.html).


## P13.3 — Autorização de consolidação de Settings (13/12/2026)

P13.2 aprovada expressamente pelo desenvolvedor. P13.3 autorizada exclusivamente no playtest isolado: reutilizar Theme e SettingsManager/serviço existente; completar somente as opções das §§1–2 e seleção persistente de idioma conforme [Localization](localization.md). Preservar Smooth fixo, renderização, zoom e regras de mundo. Verificar sete resoluções e modos efetivamente suportados, configuração real de monitor, primeira execução, Apply/confirmar em 15 s/Revert/timeout inclusive com gameplay pausado, Restore Defaults aguarda Apply, Back descarta edições, persistência e fallback de preferências inválidas. Preferências independentes de save de progressão, sem alteração de resolução do desktop por conta própria. Declarar limitações de hardware/monitor/modo exclusivo; não simular suporte. Reutilizar evidências anteriores e testar consumidores alterados em jornada/Lab; regressão integrada P13.4 e benchmark quantitativo P14 conforme [Plano Operacional](operational-development-plan.md). Não introduzir VSync, limite de FPS, seletor de filtragem ou qualidade gráfica. P13.4/P14 e migração real não autorizadas.


## P13.3 — Validação relatada de Settings (13/12/2026)

Conforme resumo do Codex, Settings consolidado em playtest isolado; Apply, confirmação, reversão, timeout durante pausa, Restore Defaults, Back, recuperação de configuração inválida e recarga passaram. Os sete presets passaram pelo filtro automatizado; validação física em dois monitores 1920×1080, sem teste nativo 4K/ultrawide. Inspeção renderizada de Settings nos 12 idiomas, incluindo CJK e cirílico; tradução integral ainda pendente. Não inferir validação física de todos os presets/modos, primeira execução, toda a jornada/Lab ou desempenho. Playtest: `tools/playtest_p04.gd -- --stock-fixture` em perfil descartável; acessar Settings pelo Santuário ou pausa. Preservar resultados e não repetir testes aprovados sem alteração material; registrar limitações para o gate integrado. P13.3 parcialmente validada, aceite integral bloqueado pela tradução, sem verificação independente. Sem migração real.

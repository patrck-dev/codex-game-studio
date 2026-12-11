# Ashen Souls — Enemy Movement Animation System 1.0

**Data:** 11/12/2026  
**Estado:** especificação para implementação; parâmetros iniciais sujeitos a playtest, ainda não validados no runtime.  
**Escopo:** todos os inimigos comuns atuais e futuros. Bosses excluídos explicitamente; sua animação terá especificação própria. Não modifica heróis.

## 1. Objetivo e assets

Criar uma caminhada procedural reutilizável para sprites estáticos de inimigos comuns (referência de 64 px de altura), combinando balanço angular suave (sway) em torno do centro dos pés e pequenos saltos verticais (bob). Preservar os sprites existentes, orientação lateral e espelhamento. Não gerar spritesheets de movimento, imagens, shaders, partículas ou sons adicionais. Sprites de ataque serão integrados posteriormente; preservar o feedback/ataque atual e prever a troca visual sem depender de assets ainda indisponíveis.

## 2. Baseline configurável

| Parâmetro | Valor inicial |
|---|---|
| walk_sway_deg | 3 graus em cada sentido (±3°) |
| walk_bob_px | 2 pixels de arte de referência acima da base |
| walk_steps_per_sec | 2,5 passos/s na velocidade de referência |
| ciclo de sway | 0,8 s na velocidade de referência (dois passos por ciclo) |
| walk_settle_sec | até 0,08 s ao parar sem ação prioritária |
| fase inicial | variável por instância no spawn/reutilização, sem sorteios a cada frame |
| escala | constante, sem squash/stretch |
| pivô | centro da base visível dos pés, configurável conforme margens transparentes |

Manter defaults compartilhados e overrides opcionais por tipo de inimigo comum; não criar um controlador por espécie. Ajustar o bob para a escala da arte existente (2 pixels para sprite de referência de 64 px), sem depender da resolução do monitor. Não presumir que a textura inteira corresponde à silhueta ou que os pés estão no último pixel da textura.

## 3. Movimento procedural

Usar fase contínua, em radianos. Em velocidade de referência: sway de 1,25 ciclos/s, bob de 2,5 ciclos/s. Exemplo de implementação (não obrigatório se visual equivalente):

```text
speed_ratio = effective_speed / reference_speed  # referência positiva configurada, guardando divisão por zero
phase = (phase + TAU * (walk_steps_per_sec / 2) * speed_ratio * delta) mod TAU
rotation = deg_to_rad(walk_sway_deg) * sin(phase)
bob_y = -walk_bob_px * abs(sin(phase))
```

A fase inicial deve ser individual e o loop contínuo; um ciclo angular completo contém dois pequenos saltos. Medir deslocamento de locomoção real após bloqueios/colisões (ou sinal equivalente confiável da arquitetura existente), não mera intenção/velocidade desejada. Usar limiar pequeno configurável para ignorar jitter, excluir teleporte/spawn/knockback e correções de separação que não sejam caminhada. Usar velocidade de referência nominal positiva e estável do tipo (ou referência compartilhada configurável), não velocidade recalculada pelo slow a cada frame. Aplicar cadência proporcional ao deslocamento, com limite de segurança configurável para velocidades extremas; atenuar amplitude em velocidades residuais se necessário. Retomar fase sem reiniciar em todo frame e sem saltos visuais perceptíveis. Ao parar, assentar suavemente em até 0,08 s; ataque/morte têm prioridade imediata. Respeitar pause e tempo de simulação.

## 4. Integração Godot e pixel art

Separar transformação visual do corpo lógico; adaptar a cena/controlador existente (ex.: Enemy root > VisualRoot > WalkPivot > Sprite2D, com origem do WalkPivot no apoio dos pés). O pivot realiza somente rotação e deslocamento vertical locais relativos à pose base; manter escala, textura e orientação. Preservar offsets de importação e posição visual neutra, aplicar espelhamento horizontal no nível adequado sem sobrescrever o sway; manter último facing quando parado ou movimento sem componente horizontal relevante. Não rotacionar/deslocar o corpo de física, hitboxes, navegação, alcance, barra de HP, marcadores ou sombra de chão. Manter a sombra na base lógica e preservar Y-sort por posição lógica, não pelo bob. Preservar filtro Linear (Smooth) conforme [Display & Rendering System](display-rendering.md) e convenções de pixel art do projeto; quantizar o bob em pixels de arte se necessário, avaliar serrilhado/flicker de rotação e reduzir amplitude se necessário. Não alterar configurações globais de renderização/câmera para resolver um efeito local. Evitar acúmulo de offsets/rotações; aplicar a pose a partir do baseline.

## 5. Estados e precedência

- Caminhando/perseguindo com deslocamento efetivo: sway + bob; lentidão reduz cadência.
- Idle, bloqueado, imobilizado ou esperando cooldown sem deslocamento: assentar em pose neutra.
- Ataque: suspender walk e restaurar imediatamente pose neutra do pivô antes de qualquer animação/feedback de ataque existente; não exigir sprite de ataque novo nem introduzir atraso de gameplay. Retomar apenas ao voltar a locomover. Preparar integração futura por estado, sem implementar o catálogo de ataques agora.
- Reações visuais existentes de hit/knockback têm prioridade sobre walk quando incompatíveis; não acrescentar stun, i-frames, redução de dano ou novas regras de reação.
- Morte: parar o loop imediatamente, preservar a pose visual atual (frame, facing, rotação e offset) sem snap para idle e aplicar Ashen Fade Effect conforme Master GDD (baseline 0,30 s). Nenhuma alteração em morte lógica, drop ou recompensa.
- Prioridade: morte > ações/reações visuais existentes incompatíveis com walk > walk > idle. Não modificar decisões de combate para satisfazer animação.
- Bosses: excluir por classificação/flag de conteúdo explícita, não por tamanho do sprite ou nível da horda. Não alterar comportamento visual existente de bosses.

## 6. Desempenho

Reutilizar script/componente e configuração compartilhada; usar atualização leve, delta e poucas operações matemáticas por entidade ativa. Não criar Tween/Timer/AnimationPlayer ou recurso/material por frame ou por passo; evitar novos nós desnecessários, alocações contínuas, corrotinas e sinais repetitivos. Preferir mecanismo de atualização existente; interromper trabalho do walk em repouso após assentar, em morte e em exclusões. Se otimização por visibilidade já existir, respeitá-la sem afetar IA/combate nem reiniciar fase de todos os inimigos ao entrar na tela. Não criar pooling ou arquitetura de renderização nova sem evidência de gargalo. Se reutilização existir, restaurar baseline visual, modulação e fase/estado ao spawn.

## 7. Critérios de aceite

- Todos os inimigos comuns existentes usam o mesmo sistema automaticamente; novos comuns podem aderir por dados, sem duplicação. Bosses ficam inalterados.
- Verificar movimento horizontal em ambos sentidos, vertical, diagonal, parada, bloqueio, perseguição, slow, imobilização, ataque, hit existente, retomada, pause e morte durante o salto. Sem afundar no chão, deriva, alteração de escala, salto excessivo, inversão indevida ou marcha no lugar.
- Sem alteração de velocidade, colisões, alcance, dano, cadência de ataque, seleção de alvo, posição de drop, economia, progressão ou efeitos de heróis. Sombra/indicadores/ordenação permanecem estáveis. Sem dependência de sprites de ataque futuros.
- Verificar alinhamento de diferentes sprites e margens transparentes; testar múltiplas resoluções/zoom existentes sem alterar câmera.
- Testar 100, 300 e 500 inimigos comuns em movimento no mesmo cenário e hardware, comparar com walk procedural desativado; registrar FPS, tempo de frame médio e picos e, quando viável, custo de script/renderização e memória. Testar também hordas entrando em combate e morrendo. Registrar resultados reais, limitações e não declarar aceitação ou desempenho comprovado só por compilação.
- Se Hero Lab ou outro cenário de teste reutiliza os inimigos comuns, deve receber a mesma implementação, sem duplicar lógica ou alterar progresso permanente.

## Referências

- [Master GDD — Direção artística e Death Effects 1.0](index.html#arte)
- [Ashen Fade Effect](index.html#morte)
- [Hero Animation System 1.1 — escopo independente](hero-animations.md)

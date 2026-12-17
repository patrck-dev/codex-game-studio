# Refinamento de cartas ofensivas — 17/12/2026

**Código publicado na main; execução Godot e aceite pendentes.**

Commit do runtime: https://github.com/patrck-dev/ashen-souls/commit/4a912a54eaef3f82c37415f903f09c2f30151cde

## Entrega

- Meteor Shower: oito impactos a cada 0,75s, primeiro pela maior concentração encontrada pela votação espacial/refinamento existentes, demais aleatórios uniformes na elipse de ativação de 250 px.
- Thunderstrike: mesma seleção, 7s, intervalo atual de 1s.
- Black Hole: centro restrito ao anel de 180–320 px, inclusive refinamento e fallback; 6s, 12 pulsos, 0,5s e 56 px/s preservados.
- Time Distortion: 6s, relógio a 18 FPS, frame 19/25 (base zero) inicia efeito; preservar fade e comportamento.
- Freeze: raio base 264,5 px, offset Y +32 px; preservadas restrições de ataques, vulnerabilidade e duração.
- Campos configuráveis activation_min_radius, activation_max_radius e first_impact_cluster no Resource das cartas. Independentes do raio de dano, câmera e zoom. Limites combat_bounds e world_bounds; fallback limitado e geométrico, não agenda efeito sem centro válido. Busca de concentração uma vez por ativação; algoritmo heurístico de grade existente, sem busca combinatória exata ou novo loop por frame.
- Textos EN/PT-BR e parâmetros apresentados no Hero Lab sincronizados; preservar fallback inglês. Sem mudança de outras cartas, saves, E11/E08.1 ou assets.

## Evidências e limitações

Comparação de commit: nove arquivos modificados, commit único publicado e head main confirmado. Revisão estática de guards de posição, parâmetros do Resource, chaves de localização e expectativas de testes. Verificação matemática independente em JavaScript: 20.000 amostras nas duas regiões, 1.000 em interseção estreita, caso de região impossível; todos válidos ou rejeitados conforme esperado. Isto **não** é teste do GDScript executado.

Testes focais atualizados em tests/soul_choices.gd: concentração inicial e impactos programados, regiões, fallback estreito/impossível, independência de zoom, parâmetros Freeze e relógio, duração/pulsos. Godot indisponível no ambiente da revisão; não houve compilação/importação, execução de testes Godot, validação renderizada, F5 ou benchmark. Não afirmar ausência de regressão de FPS sem medição. Gate: desenvolvedor sincroniza o checkout, valida pelo F5/Hero Lab e executa testes focais em perfil descartável. Sem avanço automático.

[Especificação](../roguelike-cards.md) · [Plano Operacional](../operational-development-plan.md).

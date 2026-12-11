# Ashen Souls — Enemy Animation System 2.0

**Data:** 11/12/2026. **Estado:** formato e tempos de animação implementados e aprovados nos playtests E01–E05; integração em partidas reais aprovada na E09. Substitui Enemy Movement Animation System 1.0 (inclusive a regra antiga de congelar o frame atual na morte). Escopo: comuns; bosses e heróis excluídos. Implementação e parâmetros de locomoção: [Enemy System 2.0](enemy-system-2.md). E08.1 suspende sway/bob enquanto BLOCKED, retornando à pose Idle quando não houver Attack, Hit ou Dead de prioridade superior.

## 1. Contrato do asset
Diretório do projeto Godot: res://assets/runtime/enemies/ (Windows: assets\runtime\enemies). Um PNG original por tipo de inimigo, dimensões exatas 160×160 px; grade 2×2 sem margens entre células; cada frame 80×80 px. Não converter para WebP, redimensionar, recortar/reempacotar, gerar atlas adicional ou modificar os originais. Referência visual de personagem continua a escala artística existente (80 px é tamanho da célula, não altura obrigatória da silhueta). Usar transparência original, filtro Linear/Smooth fixo, escala 1× de assets e câmera existentes.

| Frame humano | Índice Godot (zero-based) | Posição | Região x,y,w,h | Uso |
|---|---:|---|---|---|
| 1 | 0 | Superior esquerdo | 0,0,80,80 | Idle e caminhada |
| 2 | 1 | Superior direito | 80,0,80,80 | Ataque |
| 3 | 2 | Inferior esquerdo | 0,80,80,80 | Hit não fatal |
| 4 | 3 | Inferior direito | 80,80,80,80 | Morto |

Sprite2D hframes=2, vframes=2, frame=0 inicial, ou regiões equivalentes sem nova textura por instância. Validar PNGs uma vez no carregamento/catálogo; reportar caminhos incompatíveis sem presumir que qualquer PNG é um sheet ou alterar arquivos do usuário. Não tratar bosses como comuns. Um único controlador compartilhado, dados por tipo, mesma lógica para todos os sheets válidos. Manter pivô lógico no chão/pés com offsets de configuração quando necessários; não recalcular limites alfa durante a partida. Verificar alinhamento do idle, ataque, hit e cadáver; não exigir mesma altura da silhueta em todas as poses. Manter a orientação lateral com flip horizontal conforme a arte e o último facing válido. Não espelhar o corpo físico.

## 2. Caminhada procedural
Reutilizar a lógica Original comprovada no Minimal Enemy Benchmark D. Enquanto há locomoção efetiva, manter frame 0 e aplicar sway/bob visual em torno da base dos pés.
| Parâmetro | Baseline |
|---|---|
| walk_sway_deg | ±3° |
| walk_bob_px | até 2 px da arte de referência |
| walk_steps_per_sec | 2,5 passos/s na velocidade nominal |
| ciclo de sway | 0,8 s |
| walk_settle_sec | até 0,08 s ao parar sem ação prioritária |
| fase | individual no spawn, contínua enquanto caminha |

Fase proporcional ao deslocamento efetivo (ignorar teleporte e correções sem caminhada), cadência relativa à velocidade nominal positiva, limite contra valores extremos. Exemplo: phase += TAU × (steps_per_sec/2) × speed_ratio × delta; rotation = sway × sin(phase); bob = -amplitude × abs(sin(phase)). Escala constante. Usar pivô visual separado do corpo lógico, hitbox e ordenação. Não atualizar pose repetidamente em repouso. Não introduzir GPU Shader, LOD ou interpoladores por entidade por padrão. Preservar pause e avanço de um frame.

## 3. Ataque
Ao executar ataque válido, interromper sway/bob, restaurar pose neutra do pivô, mostrar o segundo frame (índice 1) pelo tempo configurável inicial de 0,15 s e retornar ao idle ou movimento. Intervalo entre ataques inicialmente 1,0 s para todos os comuns, configurável por tipo (futuro balanceamento em torno de 1 s); duração visual não é cooldown nem soma a ele. Um hit lógico por ação, no início do ataque como baseline, com alvo vivo e em alcance. Não causar dano a cada frame visual. Em espera de cooldown dentro do alcance, mostrar idle; não continuar tentando avançar contra o alvo. Não usar a recuperação de 0,5 s dos heróis nos comuns.

## 4. Hit
Dano não fatal solicita o terceiro frame (índice 2) por 0,10 s, valor inicial configurável; feedback exclusivamente visual, sem stun, slow, invencibilidade, cancelamento de ataques ou mudança de cadência. Não reiniciar o relógio visual em cada hit enquanto a pose está ativa; sem fila de hits acumulados. Ataque tem prioridade sobre hit: ignorar reação visual incompatível durante ataque, sem ignorar dano. Pivô neutro durante hit, continuar a locomoção lógica se aplicável e retomar a caminhada quando terminar. Não manter novos nós/timers por efeito, usar timestamps/dados mínimos e mudanças de frame somente quando necessário.

## 5. Morte — Ashen Fade Effect
Prioridade terminal: morte > ataque > hit > caminhada/idle. No golpe fatal, invalidar entidade logicamente e remover colisão/ações de forma segura imediatamente. Selecionar o quarto frame (índice 3), preservar último facing e ancorar cadáver no chão, sem sway/bob. Manter esse frame até remover a representação, sem retornar ao idle. Escurecimento nativo da modulação de 0 a 0,06 s, seguido de fade de opacidade até zero em 0,30 s totais (baseline existente). Nenhum shader de morte novo, partículas ou efeitos caros. Processar apenas cadáveres em fade, não todos os vivos. Reaproveitar efeito existente se compatível. Drop único na morte lógica, não após o fade. Ver [Crystal System](crystal-system.html).

## 6. Desempenho e aceite
- Nenhum processamento de status ou vulnerabilidades para produzir poses. Não criar AnimationPlayer, Timer, Tween por unidade viva ou materiais individuais a cada frame; usar rotina mínima do benchmark D como referência.
- Validar grade, offsets, facing, walking, ataque, hit sem bloquear lógica, morte em qualquer pose, pause, reset e ausência de referências residuais. Checar que dano e cristais não dependem de feedback visual. Bosses/heróis permanecem inalterados.
- Reutilizar cenário Hero Lab, 500 comuns com 60 FPS como meta em combate completo e 1.000 desejável; sem confundir benchmark mínimo com jogo real. Codex não gera builds/exportações, não roda benchmarks nem testes >30 s; desenvolvedor valida visual/FPS manualmente.
- E01 integra grade e caminhada; E02/E04/E05 implementam eventos de hit/attack/dead respectivamente, não antecipar gameplay completo.

Referências: [Master GDD](index.html), [Display & Rendering](display-rendering.md), [Enemy System 2.0](enemy-system-2.md).

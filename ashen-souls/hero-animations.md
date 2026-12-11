# Ashen Souls — Hero Animation System 1.1

**Data:** 10/12/2026 · **Status:** especificação para implementação; não validada no jogo. Revisão 1.1: caminho real dos assets, migração das subpastas legadas e Stagger Protection.
**Escopo:** 14 classes, todas as raridades, run real e Hero Lab. Substitui o uso de sprites estáticos e a regra de congelar o frame anterior à morte dos heróis. Não modifica inimigos, economia, atributos, geometria de combate ou habilidades.

## 1. Assets e convenção de arquivos

Diretório canônico confirmado pelo responsável do projeto: `res://assets/runtime/heroes/` (C:\GameDev\projects\ashen-souls\assets\runtime\heroes\). Os 28 PNGs ficam diretamente nessa pasta, não nas subpastas por classe. Não criar `assets/sprites/`. Para cada ID de classe em minúsculas, dois PNGs RGBA: `<id>.png` e `<id>-attack.png`. O barbarian.png já foi exportado e o .aseprite removido. Validar existência, extensão, dimensões e transparência; não inventar assets ausentes. Reportar erros específicos, sem declarar classe validada.

### Migração e limpeza de assets legados

O responsável autorizou remover as 14 subpastas legadas `assets/runtime/heroes/<id>/` (IDs da tabela abaixo). Antes da remoção, inventariar seu conteúdo e auditar referências estáticas/dinâmicas (cenas, recursos, scripts, catálogos, UI, cartas, loja, retratos, Mastery Tree, variantes, invocações e Hero Lab). Migrar dependências para os novos spritesheets/AtlasTexture, preservando a apresentação e funcionalidades; se houver recurso exclusivo ainda necessário, realocá-lo sem perda antes de remover a pasta, ou manter a pasta e reportar o bloqueio. Apagar apenas as subpastas legadas que estiverem livres de dependências; preservar os 28 PNGs na raiz, .gitkeep e demais assets não relacionados. Não remover fallback necessário enquanto houver assets faltantes. Verificar importação e referências ausentes após limpeza.

### Sheet principal: 256 × 192, células 64 × 64

Grade 4 × 3, sem margem ou espaçamento. Coordenadas (x,y) em pixels, origem no canto superior esquerdo.

| Estado | Células (coluna,linha), base zero | Região |
| --- | --- | --- |
| idle | (0,0), (1,0), (2,0), (3,0) | y=0, x=0/64/128/192 |
| run | (0,1), (1,1), (2,1), (3,1) | y=64, x=0/64/128/192 |
| hit | (0,2) | x=0, y=128 |
| faint | (1,2) | x=64, y=128 |

Ignorar as duas células restantes. Cada região tem 64 × 64.

### Sheet de skill: 256 × 256, células 128 × 128

Nome legado `-attack.png`. Ordem de leitura: esquerda → direita, cima → baixo. Frames 1/2/3/4 correspondem a (0,0)/(128,0)/(0,128)/(128,128). Cada região tem 128 × 128. Skill usa todos os quatro frames, básico usa exclusivamente o frame indicado, sem recortar a arma ou redimensionar o personagem.

| ID | Frame do básico (base 1) | Índice base 0 |
| --- | ---: | ---: |
| alchemist | 3 | 2 |
| archer | 2 | 1 |
| assassin | 3 | 2 |
| barbarian | 3 | 2 |
| bard | 2 | 1 |
| cleric | 2 | 1 |
| druid | 3 | 2 |
| firemage | 2 | 1 |
| guardian | 3 | 2 |
| knight | 4 | 3 |
| lancer | 4 | 3 |
| mage | 4 | 3 |
| necromancer | 1 | 0 |
| paladin | 3 | 2 |

## 2. Apresentação e estados

Preferir controlador visual único, AnimatedSprite2D/SpriteFrames com AtlasTexture ou equivalente da arquitetura existente, recursos compartilhados por classe e offsets/pivôs configuráveis por frame quando necessário. Não criar recursos por ataque. Manter escala, posição lógica, colisão, hitboxes, alcance, seleção e HUD independentes do tamanho do retângulo de textura. Alinhar pelo apoio dos pés/pivô comum; calibrar diferenças de composição das células de 64/128 px, sem eliminar o avanço intencional do golpe. Espelhar offsets e sprites juntos; filtro Linear (Smooth) conforme [Display & Rendering System](display-rendering.md), transparência e importação na resolução artística original. Validar ausência de vazamento entre frames do atlas. Manter orientação horizontal anterior quando parado ou vertical, usar direção do alvo/ação quando aplicável. Não trocar orientação no meio da ação sem necessidade. Não reiniciar animação a cada tick. Uma única representação visual do herói.

| Estado | Frames | Baseline visual configurável | Loop |
| --- | ---: | --- | --- |
| idle | 4 | 4 FPS | sim |
| run | 4 | 8 FPS | sim |
| basic_attack | 1 | 0,15 s | não |
| skill | 4 | 8 FPS (~0,5 s) | não |
| hit | 1 | 0,5 s | não |
| faint | 1 | 0,10 s antes do efeito, manter até fim | não |

Prioridade visual: faint/morte > hit > ação em execução (skill ou básico, mutuamente exclusivos) > run > idle. Skill pronta tem prioridade na próxima ação válida conforme catálogo, não cancela básico iniciado. Idle quando sem deslocamento efetivo e sem ação prioritária; run apenas com locomoção efetiva, nunca quando bloqueado, nem por teleporte manual. Preservar a fase da animação quando o estado não muda.

## 3. Contrato com combate

Referências normativas: [Master GDD](index.html), [Hero Basic Attacks 1.0](hero-basic-attacks.html), [Hero Skills 1.1](hero-skills.html).
O combate é a autoridade de eventos. Não aplicar dano em todo frame, nem transformar animation_finished em segundo evento de dano/cast. Básico: pose única na janela de aplicação existente; skill: 1→2→3→4, uma vez por cast válido. Configurar o frame visual de aplicação por classe conforme a arte e ação existente, ajustando a apresentação à janela lógica (inclusive velocidade visual se necessário). Não criar wind-up, dano ou atraso extra só por causa do sprite; não disparar duas vezes projétil, buff, cura, invocação ou efeito. Se outra ação válida precisa substituir o visual, não atrasar a lógica para terminar a animação. Não esperar impacto remoto, duração de VFX, buffs, DoT ou invocações para concluir a execução.

Preservar ATK SPD e Skill CDR independentes, carga inicial, prioridade e regras de alvo. Preservar recuperação de locomoção autônoma de 0,5 s após último hit melee ou lançamento/aplicação da ação. Não somar duração visual à recuperação, nem acrescentar recuperação aos cooldowns. Nova ação válida durante recuperação renova a janela conforme regra vigente. Retomar IA sem âncora territorial; manter reposicionamento manual válido e cooldown vigente. Zerar intenção/velocidade durante bloqueio, inclusive steering/avoidance; timers usam tempo de simulação.

## 4. Hit reaction

Ao receber dano efetivo não fatal, mostrar imediatamente o único frame hit e suspender locomoção autônoma por 0,5 s de simulação. Enquanto durar, manter o frame e a orientação, sem novos inícios de ataques/casts (decisão de integração inicial para preservar a leitura do congelamento); timers de carga/cadência continuam correndo, sem reset ou consumo por tentativa bloqueada. Ação já iniciada não é duplicada, reiniciada nem cancelada por hit: preservar sua resolução lógica e, ao terminar hit, retomar apresentação somente se ainda pertinente. A morte continua cancelando efeitos ainda não executados. Não tornar invulnerável, não reagir a zero de dano à vida e não usar hit em dano fatal. Na configuração inicial, não aplicar redução adicional de dano.

### Stagger Protection — revisão 1.1

Por herói, configurar `hit_duration = 0.5` s e `stagger_protection_duration = 1.0` s. Ao iniciar hit no instante t, congelar por 0,5 s; ao terminar, entrar imediatamente em proteção contra novas reações por mais 1,0 s, sem bloquear atuação normal por causa dessa proteção. Próxima reação elegível somente a partir de t + 1,5 s, quando houver novo dano efetivo não fatal; não enfileirar reações suprimidas, não reproduzir hit automaticamente ao expirar e não reiniciar/estender qualquer janela com novos danos. Durante ambas as janelas, todos os ataques inimigos continuam sendo processados conforme o combate vigente. Sem imunidade a dano, sem i-frames. Dano fatal tem prioridade e encerra ambas as janelas. Usar tempo de simulação e timers por unidade; pausa e velocidade devem afetá-los consistentemente. Com valores iniciais, o limite teórico de congelamento causado apenas por hit é 0,5/1,5 = 33,3% sob ataques contínuos.

**Baseline A (run e Hero Lab):** `stagger_protection_damage_reduction = 0.0`, dano normal inclusive durante a proteção. **Experimento B (Hero Lab):** permitir override temporário de 0,25 (25%) exclusivamente durante o segundo de proteção após hit, nunca durante a reação inicial. Aplicar ao dano residual que atingiria HP após defesas/escudos existentes, uma única vez na rotina de dano compartilhada, antes da decisão de dano fatal; manter precisão e regras existentes. Não alterar consumo de escudo, frequência dos inimigos, imunidades existentes ou outros atributos. Parâmetro limitado a valores entre 0 e 1, sem opção de invencibilidade no playtest; limitar máximo configurável a 0,25 nesta entrega. Override isolado no Hero Lab, sem persistir ou alterar a run normal. Não promover B a baseline sem aprovação. Medir tempo vivo, DPS, tempo de congelamento e danos recebidos em cenários idênticos, especialmente Guardian/Knight/Paladin cercados. Se a arquitetura não permitir integrar a redução com segurança, entregar baseline A e reportar B como pendente.

 Hit e recuperação de ação são bloqueios independentes, sobrepostos (não somar durações automaticamente). Reposicionamento manual válido segue regra vigente, sem limpar nenhum bloqueio. Após liberar, reavaliar IA e escolher estado correto, sem forçar run ou restaurar alvo morto. Ações previamente emitidas seguem política vigente.

## 5. Faint e Ashen Death Effect

HP zero: executar morte lógica imediatamente, uma única vez; invalidar alvo, seleção/arraste, colisões, IA e ações não emitidas. Cancelar hit/loops e recuperação. Selecionar frame faint (sheet principal x64,y128) na mesma posição, escala e orientação. Manter visível por 0,10 s de simulação (baseline ajustável, garantir apresentação antes do efeito) e então iniciar o Ashen Death Effect existente de ~1,3 s sobre esse frame, congelado até a dissolução terminar. Não ressuscitar, piscar para idle ou usar frame de ataque como base da morte. Preservar dessaturação, dissolução, cinzas e limpeza; shader precisa considerar a região real do atlas, alfa e espelhamento. Atraso exclusivamente visual, sem adiar morte, condições de fim de run ou registros. Não alterar Ashen Fade Effect dos inimigos nem drops.

## 6. Validação e aceite

- Confirmar migração de referências e remoção segura das subpastas legadas; validar UI, retratos, loja e Hero Lab após a limpeza.
- Carregar os 28 PNGs; validar recortes, contagem e ordem para as 14 classes, incluindo barbarian e guardian. Verificar ambos os sentidos e todas as raridades.
- Idle/run em patrulha, perseguição, parada e movimento vertical; transições sem saltos de escala/pivô, corte de armas ou quadros vazios.
- Básico usa exclusivamente o frame da tabela; skill usa os quatro quadros em ordem quando não preemptada por hit/morte ou ação válida; checar aplicação visual e lógica única, inclusive multi-hit previsto no catálogo.
- Conferir cadência, cooldown, recuperação de 0,5 s, skill pronta, buffs, projéteis e invocações; nenhum dano adicional ou atraso imposto por animação.
- Testar hit isolado, dano repetido em t=0,1/0,49/0,5/1,49 s sem reiniciar reação, próximo dano em t>=1,5 s iniciando nova reação, ausência de hit automático após proteção, dano absorvido, hit durante básico/skill/recuperação, reposicionamento e pausa/velocidade de jogo; medir stunlock/DPS. Verificar dano normal durante ambas as janelas no baseline A, redução de 25% somente durante proteção no experimento B, morte fatal durante ambas, timers por herói e isolamento do Hero Lab.
- Testar golpe fatal em todos os estados, faint antes do efeito, dissolução correta na região, mortes simultâneas, ausência de ataques póstumos não emitidos, limpeza e troca de cena.
- Hero Lab usa exatamente controlador e lógica da run, sem modificar save/economia; permitir observar e reproduzir os estados com controles de teste existentes ou mínimos, sem lógica paralela.
- Perfil de desempenho em cenário representativo com dezenas/centenas de entidades: comparar tempo de frame e memória antes/depois; não duplicar texturas por herói nem gerar atlas a cada ação.
- Registrar arquivos modificados, parâmetros/offsets/frame de aplicação por classe, testes executados, limitações e pendências. Compilação não é teste funcional. Estado final somente implementado/testado conforme evidências reais.

**Decisões iniciais de integração sujeitas a playtest:** FPS/duração visual, 0,10 s de pré-efeito, hit sem renovação e sem início de novas ações enquanto ativo, proteção de 1 s contada após a reação e redução experimental de 25% isolada no Hero Lab. O caminho de assets foi confirmado pelo responsável. Não alterar as regras explícitas de 0,5 s de hit e recuperação ou ativar redução de dano na run sem nova aprovação.

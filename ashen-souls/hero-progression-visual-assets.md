# Ashen Souls — Hero Progression Visual Effects 1.0

**13/12/2026 — Categoria 06.1 do roadmap visual.** Produção artística das quatro animações de progressão recebida do desenvolvedor. Complementa [Hero Progression](hero-progression.md), [Hero Animations](hero-animations.md) e [Run Progression](run-progression.md). Não altera mecânicas nem antecipa implementação.

## 1. Inventário e configuração proposta

| Efeito | Spritesheet | Frame | Frames | Tempo por frame | Duração | Loop |
|---|---|---|---:|---:|---:|---|
| Level Up | 256×256 | 128×128 | 4 | 150 ms | 0,6 s | Não |
| Level 5 Aura | 256×256 | 128×128 | 4 | 300 ms | 1,2 s | Sim |
| Soul Awakening | 256×256 | 128×128 | 4 | 250 ms | 1,0 s | Não |
| Reincarnation | 256×256 | 128×128 | 4 | 200 ms | 0,8 s | Não |

Grid 2×2, ordem de leitura superior esquerda, superior direita, inferior esquerda, inferior direita. Total previsto/recebido: quatro animações distintas, 16 frames. Dimensões das três primeiras animações entregues (Level Up, Level 5 Aura, Reincarnation) verificadas no ZIP anterior; Soul Awakening recebido nesta revisão, com a referência visual correspondente ao grid previsto. Durações propostas, sujeitas à validação em jogo.

## 2. Identidade visual e aplicação

- **Level Up:** anel dourado sob os pés, expansão, feixes ascendentes, dissipação. Feedback breve a cada evolução, sem pausa.
- **Level 5 Aura:** aura espiritual persistente discreta, enquanto o herói de nível 5 estiver vivo na run, independentemente do despertar permanente da classe. Remover ao encerrar instância/run.
- **Soul Awakening:** cinzas e energia branco-marfim/dourada em espiral ascendente, concentração, clarão e dissipação; sprite exclusivo entregue na revisão final, sem substituir por Level Up. Acionar somente no primeiro despertar permanente da classe, idempotente inclusive com duplicatas. Preservar notificação Soul Awakened, registro nos resultados e indicador de novidade em Heroes conforme Hero Progression. Priorizar este efeito sobre Level Up coincidente como tratamento visual proposto; aura de nível 5 continua após o efeito.
- **Reincarnation:** cinzas cinza e marfim, espiral espiritual, materialização e dispersão. Sincronizar com o fluxo de reencarnação autorizado; não ressuscitar por efeito visual.

## 3. Integração futura

Efeitos independentes dos sprites de personagens, reutilizáveis nas 14 classes. Altura de referência do herói: 64 px. Pivô de referência inicialmente proposto no frame: (64,104), a validar nos PNGs reais; manter os pés alinhados e evitar saltos de posição. Preservar transparência e pixel art original; não aplicar suavização ao arquivo-fonte. Manter filtragem Smooth aprovada no runtime. Validar ordem de desenho, contraste em todos os biomas, dissipação e loop. Nenhum efeito aplica dano, bônus, invulnerabilidade, pausa, reset de cooldown ou bloqueio de movimentação/ataque. Usar animações leves, sem luz dinâmica individual, sem introduzir efeitos persistentes nos inimigos comuns. Respeitar meta de desempenho de 500 inimigos comuns simultâneos a 60 FPS, sujeita à validação.

## 4. Arquivos e estado

Fonte: ZIP atualizado `Animações de progressão dos heróis.zip`, enviado pelo desenvolvedor, e preview de Soul Awakening na conversa. Por solicitação do desenvolvedor, esta revisão é exclusivamente documental: não reabrir, reprocessar, recortar ou publicar o ZIP atualizado. A validação anterior identificou duplicidades byte a byte de level-up.png/level-up2.png e Reincarnation.png/Reincarnation2.png; não contar esses pares como efeitos distintos. O estado das duplicidades e dos arquivos Aseprite no ZIP atualizado não foi reconferido.

Nomes propostos para arquivamento final: fx-level-up, fx-max-level-aura, fx-soul-awakening, fx-reincarnation. A organização final dos binários, manifesto, recortes do Soul Awakening e publicação no repositório permanecem pendentes. Não declarar integrados os arquivos.

- [x] Quatro animações recebidas; produção artística do Grupo 06.1 concluída.
- [x] Direção visual, configuração proposta e regras de integração registradas.
- [ ] Conferência técnica final do ZIP atualizado e arquivamento dos binários.
- [ ] Validação de pivô, timing, loop, gatilhos e desempenho em runtime autorizado.

Próxima frente artística: cursores personalizados, conforme roadmap Categoria 06. Os demais indicadores de combate e sombra universal permanecem pendentes. Não iniciar implementação automaticamente.


**Atualização da Categoria 06:** [Combat Indicators — Visual Assets 1.0](combat-indicators-visual-assets.md) consolida cursores, sombras, seleção e indicadores nativos; produção gráfica recebida, integração pendente. A lista de frentes pendentes acima corresponde ao registro original da Categoria 06.1.

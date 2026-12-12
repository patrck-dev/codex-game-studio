# Ashen Souls — Plano de desenvolvimento do protótipo

> **12/12/2026 — Plano histórico v0.1.** Para o produto completo consultar [Master GDD 0.18](index.html) e [Roadmap](development-roadmap.md). Não reimplementar etapas do protótipo nem regras substituídas.

> **Atualização de 10/12/2026 — Cristais:** [Crystal Drop & Collection System 1.1](crystal-system.html) é a especificação vigente de drop por nível, coleta e contabilização. Prevalece sobre regras anteriores conflitantes: exatamente um cristal por inimigo derrotado, com cor sorteada por nível; um colorido substitui o branco e nunca é adicional. O drop exclusivamente branco e o branco garantido mais extra são históricos. Os limiares e o escopo histórico de níveis não são ampliados por este update. O estado da implementação deve ser verificado no projeto local.

**Revisão:** 0.1 — 07/12/2026  
**Estado:** planejado; criação do projeto local ainda não confirmada.  
**Marco:** protótipo jogável, com uma run completa até o boss do nível 3, executável em Windows x64.

## 1. Fontes de verdade e escopo

- [Master GDD](index.html): visão do produto e backlog futuro.
- [Prototype Specification](prototype.html): regras, parâmetros provisórios e critérios de aceite P01–P11; prevalece para o gameplay imediato.
- [Contexto do GameDev Studio](https://github.com/patrck-dev/manual-gamedev-studio/blob/main/CONTEXTO.md): ambiente, capacidades comprovadas e pendências.
- [Studio README](https://github.com/patrck-dev/studio/blob/main/README.md) e [AGENTS.md](https://github.com/patrck-dev/studio/blob/main/AGENTS.md): instruções operacionais.
- [GameDev Lab](https://github.com/patrck-dev/gamedev-lab): laboratório separado, não é a produção.

Este plano define sequência, entregas e dependências; não substitui a especificação funcional. Não ampliar escopo automaticamente. O protótipo usa Knight, Mage e Archer, três raridades (Common 4 HP/1 ATK; Rare 6/2; Epic 8/3), 3 pacotes gratuitos por run como default de teste, combate automático, torre central, drag and drop com cooldown global de 5 s, cristais automáticos, níveis 1/2/3 (20 e 50 cristais para transições), boss único e resultados. Vitória com boss derrotado e torre viva; derrota com torre destruída, inclusive empate no mesmo tick. Saldo separado da run, mantido na sessão e creditado uma única vez inclusive na derrota. Consulte a especificação para detalhes de alvo, spawn, parâmetros, transições e testes.

Fora de escopo: outros 11 heróis funcionais, habilidades, skill trees, economia comercial, persistência em disco, níveis 4–10, integração Steam, arte/áudio definitivos e animações de personagens.

## 2. Ambiente e criação

O Studio v0.1.0 está operacional segundo a documentação. Não é necessário completar os benchmarks de animação do Lab, testar novamente toda a infraestrutura ou instalar ferramentas para iniciar. Descoberta automática de agentes e delegação nativa ainda não comprovadas; use carregamento explícito e fallback ao agente principal.

| Item | Configuração inicial |
|---|---|
| Projeto Ambiente | C:/GameDev |
| Infraestrutura | C:/GameDev/studio |
| Laboratório | C:/GameDev/projects/gamedev-lab |
| Produção | C:/GameDev/projects/ashen-souls |
| Engine | Godot 4.7.2; Compatibility |
| Código | GDScript tipado |
| Ferramentas | Aseprite, Python 3.12, Git/GitHub Desktop |
| Viewport / janela inicial | 640 × 360 / 1280 × 720; 16:9 |
| Escala / filtro | Referência histórica: integer scaling / nearest neighbor. Substituída pelo padrão atual [Display & Rendering System](display-rendering.md): Linear (Smooth), escala proporcional. |
| Plataforma | Windows x64 |
| Versão inicial proposta | 0.1.0 |

Manter o viewport do Starter Kit inicialmente; confirmar proporção e legibilidade com os sprites reais antes de fixar a escala (1280 × 720 de viewport é uma alternativa a avaliar, não uma decisão tomada).

No workspace **Ambiente**, inspecionar o estado do Studio, a disponibilidade de `config/tools.local.json`, executáveis, Starter Kit e destino. Preservar alterações locais. Na raiz do Studio, o Codex executa:

```powershell
python tools/new_game.py "Ashen Souls" ashen-souls
```

Usar o Python configurado se o alias não funcionar. Não recriar ou sobrescrever destino existente; inspecionar e relatar se houver conflito. O gerador cria Git independente em main, copia o template e estabelece `.studio-path` (normalmente ../../studio). Validar na raiz do jogo:

```powershell
python tools/validate.py --test-input
```

Depois, adicionar a pasta do jogo ao Codex Desktop e importar `project.godot` no Godot. O código de produção terá um repositório privado independente proposto: `patrck-dev/ashen-souls`. O repositório codex-game-studio continua dedicado ao planejamento. Commits, remotos e publicação do novo jogo requerem autorização; não inicializar Git na raiz C:/GameDev.

## 3. Arte do protótipo — sprites estáticos

**Decisão aprovada em 07/12/2026:** uma única imagem estática por herói e tipo de inimigo, incluindo boss. A torre também usa o asset estático fornecido. Não há animação de personagem no protótipo.

- Usar `Sprite2D` com textura PNG; 64 × 64 px é a referência para personagens, sem redimensionar originais automaticamente.
- A entidade se desloca normalmente pelo mundo (movimento lógico em qualquer direção), levando consigo o sprite, sem alternar frames, deformar ou animar a imagem.
- Usar `flip_h` para obter esquerda/direita a partir da mesma textura, conforme orientação original e componente horizontal do movimento. Conservar última orientação quando parado ou em movimento exclusivamente vertical.
- Ataques são funcionais por alcance, alvo, cooldown e dano; projéteis simples permanecem conforme especificação. Não há animação de ataque.
- HP ≤ 0: marcar morte terminal, impedir novos ataques e colisões, processar o evento/recompensa uma única vez quando aplicável e ocultar/remover imediatamente a entidade e o sprite. Sem esperar animação, cadáver ou efeito. Usar remoção segura do nó (por exemplo, queue_free) após invalidar o estado.
- Futuro: spritesheets de movimento e ataque por personagem e efeito de morte. Separar lógica do visual para facilitar essa evolução. Não implementar SpriteFrames, AnimatedSprite2D, máquinas de estados visuais ou geração de animações antecipadamente.
- A validação de animações do GameDev Lab permanece independente. Não alterar as skills centrais do Studio para impor esta decisão específica a todos os jogos.

## 4. Organização e ingestão dos assets

Após concluir a fundação, antes da arena, o usuário copia seus arquivos existentes para:
 
```text
C:/GameDev/projects/ashen-souls/assets/
  source/
    .gdignore
    heroes/<id>/
    enemies/<id>/
    tower/
    environment/
    ui/
    effects/
  runtime/
    heroes/<id>/sprite.png
    enemies/<id>/sprite.png
    tower/sprite.png
    environment/
    ui/
    effects/
```

Pastas complementares são propostas de organização; não precisam de conteúdo agora. Copiar PNGs originais e editáveis Aseprite para source, não para runtime. Exemplos: source/heroes/knight/, source/heroes/mage/, source/heroes/archer/. Preservar nomes e arquivos originais; o Codex cria derivados de runtime com IDs estáveis em minúsculas. Manter .gdignore em source. O Codex inventaria os arquivos, verifica dimensões, transparência, orientação, integridade, alinhamento dos pés, escala e legibilidade; usa Python/Aseprite e ferramentas locais existentes apenas quando necessário. Preservar os 14 heróis disponíveis no catálogo, mas integrar funcionalmente apenas três. Caso falte inimigo/boss/torre ou outra imagem, registrar e usar placeholder temporário, sem gerar arte nem consumir créditos sem autorização. Não exigir spritesheets, JSON de frames ou animações. Registrar inventário, arquivos ausentes e proporções no projeto.

## 5. Arquitetura inicial proposta

Cenas reutilizáveis, composição e GDScript tipado. Separar dados configuráveis do runtime (Resources/.tres quando apropriado), entidades, controladores de run, sistemas, UI e testes. Sugestões, não classes obrigatórias antecipadamente: Hero, Enemy, Boss, Tower, Projectile, Crystal; RunController, PackService, SpawnController, HordeController, MoveController e HUD. Usar seed configurável, IDs estáveis e desempate determinístico. O estado de combate não depende de callbacks de animações; evitar abstrações/frameworks prematuros. Distâncias referem-se ao mundo de referência, não a pixels da janela.

## 6. Roadmap incremental

Status inicial: todas as etapas pendentes até evidência de execução. Trabalhar uma etapa por vez e validar a entrega antes de prosseguir. Critérios P01–P11 referem-se à Prototype Specification; a tabela indica cobertura incremental, não substitui o aceite final.

| Etapa | Objetivo e tarefas | Dependência | Entrega e aceite | Verificação |
|---|---|---|---|---|
| 01 — Fundação | Criar pelo Starter Kit; conferir vínculo, configurações, Git, estrutura de assets e documentação; registrar roadmap | Studio operacional | Projeto abre e executa; estrutura independente e pronta para receber assets | validate.py --test-input; inspeção visual inicial |
| 02 — Assets | Inventariar originais, exportar PNGs, classificar IDs, validar orientação, transparência, escala; cena de inspeção visual | 01 + arquivos do usuário | Knight/Mage/Archer, inimigos e torre visíveis ou lacunas documentadas; proporção aprovada | Inspeção de arquivos e playtest visual; validação headless |
| 03 — Arena e torre | Câmera fixa, cenário sem obstáculos, torre central, limites e zonas de spawn; Sprite2D estáticos | 02 | Primeira cena representativa, enquadramento e posições válidas | Teste visual e smoke; base para P03 |
| 04 — Inimigos e combate da torre | Spawn fora da câmera, movimento por translação/flip, HP, alvo vivo mais próximo, alcance, cooldown, projétil, dano e remoção imediata | 03 | Torre combate automaticamente; inimigos avançam e causam dano; mortes sem duplicação | P03, P04 e parte de P05/P09 |
| 05 — Heróis | Knight, Mage, Archer; raridade, estados Idle/Chase/Attack/Return/Death, anchor, ataques e morte; dados configuráveis | 04 | Três classes funcionais; não dependem de animações | P02, P03, P05 |
| 06 — Reposicionamento e orientação | Drag and drop válido/ inválido, cooldown global, feedback; conferir translação e flip de todos os personagens | 05 | Reposicionamento instantâneo redefine anchor; cooldown 5 s; morte remove sprite; sem animações | P06, regressão P05; mouse físico e inspeção visual |
| 07 — Cristais, hordas e boss | Recompensa automática idempotente; transições 20/50; boss único; parar spawns regulares na fase boss; vitória/derrota | 06 | Combate completo até L3, sem L4; eventos terminais congelam a run | P07–P09, incluindo empate |
| 08 — Pacotes e fluxo de run | Menu, sorteio por seed, raridade, preparação sem spawn inimigo, combate, resultado, saldo da sessão, reinício | 07 | Core loop completo, sem estado residual; recompensa única | P01, P02, P10, regressão P07–P09 |
| 09 — HUD e balanceamento | HP, cristais, nível, cooldown, feedback de seleção/raridade e estatísticas; ajustar defaults após playtests | 08 | Run legível e compreensível; parâmetros e ajustes documentados | P06, P10 e playtests com seeds; medir duração, mortes, agência e gargalos |
| 10 — Aceite e build | Regressão P01–P11, uma vitória e uma derrota com seed controlada, playtest, exportar Windows x64 | 09 | Protótipo executável validado; relatório de testes e limitações | Headless, P01–P11, inspeção visual, build e smoke no Windows |

O combate vem antes do menu para reduzir risco do core gameplay. Interfaces provisórias de teste podem ser usadas até a etapa 08. Os parâmetros de balanceamento são configuráveis; não mudar regras confirmadas sem decisão do usuário.

## 7. Documentação e fluxo de agentes

- `AGENTS.md`: instruções permanentes; regra de sprites estáticos específica do jogo.
- `README.md`: execução e configuração.
- `docs/GAME_DESIGN.md`: resumo funcional e referências à versão vigente do GDD/protótipo.
- `docs/TASKS.md`: etapas, dependências, critérios, testes, pendências e status.
- `docs/DECISIONS.md`: decisões datadas, razões e consequências.
- `docs/CONTEXT.md` (novo, proposto): continuidade, fontes, arquitetura atual, etapa e próxima tarefa. Não duplicar todo o GDD.

Usuário aprova direção criativa, prioridades e aceite; ChatGPT auxilia planejamento e revisão; Codex Desktop coordena e implementa como Game Director técnico. Ler explicitamente AGENTS.md e apenas skills pertinentes: studio-doctor, godot-validation, aseprite-validation, pixel-art-pipeline, pixel-art-pixellab, game-build. Perfis existentes godot-developer e pixel-art-technician; um agente principal por padrão e no máximo um subagente quando houver benefício. Se descoberta/delegação não estiver disponível, carregar instruções explicitamente e executar diretamente. Não instalar ferramentas, alterar sandbox/configurações globais, gastar créditos, usar serviços pagos, realizar ações destrutivas ou publicar sem autorização. Não repetir testes sem motivo; no máximo duas correções automáticas do mesmo problema técnico, depois relatar bloqueio.

## 8. Validação e definição de pronto

Preservar marcador GODOT_SMOKE_OK sob --studio-validate após inicialização real da cena; adaptar os testes do Starter Kit quando a cena demonstrativa for substituída. Executar validação pertinente a cada etapa. Testes headless não substituem avaliação visual, mouse físico ou desempenho. Ao final, verificar P01–P11 e exportar pelo Studio:

```powershell
python -B tools/build.py ../projects/ashen-souls --version 0.1.0 --mode release --zip --smoke
```

Usar versão/destino novo se já existir; preservar EXE/PCK/DLLs juntos. Builds, caches, segredos e configuração local ficam fora do Git. Entregar resultados dos testes, evidência de vitória/derrota e build Windows. Não exigir animações, efeitos de morte, arte definitiva ou balanceamento comercial para concluir o protótipo.

## 9. Próxima ação

No projeto Ambiente do Codex Desktop, autorizar apenas a etapa 01. Depois adicionar o workspace Ashen Souls, importar project.godot no Godot, copiar os originais para assets/source e iniciar a etapa 02 no projeto exclusivo. Revisar GitHub Desktop e publicar o repositório privado somente após autorização. Registrar ao fim de cada sessão alterações, testes, pendências, decisões e próxima tarefa.

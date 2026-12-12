# Ashen Souls — Roadmap da visão completa 1.0

**12/12/2026 — Planejamento aprovado, não ordem de implementação imediata.** O protótipo funciona e Lightweight Enemy E11 foi aprovado; esta revisão não autoriza reescrever combate ou marcar sistemas novos como entregues.

| Fase | Escopo | Critério de saída |
|---|---|---|
| 1 Fundação | Auditar código/saves, localização, Ashes, estados da run e contratos de progressão | Migração desenhada, coleta e saves preservados, testes de regressão |
| 2 Núcleo | Soul Contracts, Soul Bar, cartas, mira de habilidades, recrutamento durante combate | Loop funcional de escolha/pausa/recrutamento, tier correto, sem raridade individual |
| 3 Heróis | XP, níveis 1–5, aura, Soul Awakening, Hero Souls | Evolução e despertar validados em todas as classes, incluindo suporte |
| 4 Metaprogressão | Heroes/Soul Mastery, Mastery Tree global, Santuário | Migração das 56 melhorias, efeitos reais, UI e saves |
| 5 Variedade | Eventos, baús, relíquias, slots 1–4 | Catálogos iniciais, recompensas e equipamento validados |
| 6 Jornada | Enemy Director, catálogo de atributos fixos, chefes 1–3 caveiras, 5 profundidades e transições | Progressão e desempenho medidos, bosses integrados sem quebrar comuns |
| 7 Finalização | Demon Lord, balanceamento, áudio, UI, 12 idiomas, otimização | Jornada completa, testes e aceite do desenvolvedor |

Dependências: especificar cada sistema antes do prompt de implementação; usar arquitetura existente, dados configuráveis, resolvers compartilhados, Hero Lab sem alterações de progresso, validação funcional e benchmarks. Separar planejamento, implementação, validação e aceite. Não presumir que compilar é validar. A cada fase, auditar estado local, registrar alterações, critérios de aceite e pendências; preservar E11, animações, ataque básico, skills e regras de posicionamento. Não iniciar fases futuras automaticamente.
Pendências prioritárias: calibração de Ashes (1 por inimigo, 10 por chefe regular), Soul Bar (+10 por escolha), densidade e frequência de cartas, calibração de XP coletiva (1 por comum, 10 por chefe, limiares 15/40/75/120) e bônus lineares de atributos/intervalo básico (−5% por evolução provisório), curva de Threat Budget, pesos e frequência de spawns (5 etapas de 4 min, pools e Threat Cost inicial aprovados), efeitos e custos individuais, migração de raridade/maestrias/reservas e upgrades de chances, limites de equipe, implementação e validação das 51 cartas aprovadas, implementação e validação dos quatro World Events aprovados (frequência, objetivos, recompensas e integração), implementação e validação das 20 relíquias aprovadas (coleção, pity, slots, loadout e efeitos), parâmetros e validação das habilidades/atributos de chefes (classificação e conceitos aprovados), calibração dos pesos contextuais e tiers de cartas aprovados (contratos Rare/Epic independentes da loja, sem garantia de categoria), pós-vitória, regras de abandono/crash. Não fixar números não aprovados. Meta quantitativa do combate completo: 500 comuns a 60 FPS ainda exige medição.

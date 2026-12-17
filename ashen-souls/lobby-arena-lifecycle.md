# Ashen Souls — Ciclo de vida do Lobby e da Arena

**Data:** 17/12/2026  
**Status:** arquitetura aprovada; implementação e validação manual pendentes.

## Objetivo e diagnóstico

Eliminar travamentos na navegação, especialmente em Masteries, e separar os recursos do Lobby dos recursos da Arena. Em `scripts/session/sanctuary_flow.gd`, as telas são instanciadas antes do fade e descartadas ao sair da aba. Essa construção síncrona é uma causa provável do atraso. A origem do flash de cena após a splash ainda deve ser confirmada.

## Fluxo de inicialização

Splash Screen → Loading (somente se necessário) → Sanctuary.

Preservar a splash oficial, eliminar a exibição intermediária de menus antigos e realizar transição suave. Se necessário, reutilizar o loading existente com progresso real e duração visual mínima de 1,5 segundo; não impor loading artificial quando desnecessário.

## Lobby

- Preparar Sanctuary, Masteries, Heroes, Relics e Bestiary integralmente antes de disponibilizar a navegação, incluindo instâncias, fundos, texturas, ícones e componentes.
- Reutilizar instâncias; não carregar recursos nem reconstruir telas integralmente ao trocar de aba.
- Atualizar somente dados alterados e preservar o fade de 0,24 segundo, incluindo fundo e conteúdo.
- Desativar processamento e interação das interfaces ocultas.

## Lobby → Arena

Ao iniciar efetivamente a batalha, destruir as interfaces do Lobby e liberar referências aos recursos exclusivos, incluindo preloads, caches, sinais e callbacks que impeçam sua liberação. Preservar dados de sessão, progressão e recursos compartilhados necessários. Nenhum processamento exclusivo do Lobby deve permanecer ativo. Preservar a preparação da partida e seu cancelamento.

## Arena → Lobby

Descarregar a Arena e liberar seus recursos exclusivos, preservar resultados e dados de sessão, preparar novamente todas as interfaces do Lobby antes de exibir a navegação e atualizar os dados de progressão. Reutilizar o loading existente se necessário.

## Restrições e execução pelo Codex

Implementar em uma única etapa, com economia obrigatória de tokens, tempo e processamento. Investigar apenas arquivos pertinentes, reutilizar mecanismos existentes e evitar auditorias gerais, refatorações paralelas e complexidade desnecessária. Preservar layouts, Masteries, Settings, compras, economia, progressão, combate e estrutura dos saves.

Não executar builds, exportações, playtests, testes automatizados de runtime, benchmarks, medições de FPS ou testes de memória. Realizar apenas verificações estáticas indispensáveis. Entregar no projeto principal para F5, com relatório conciso de arquivos alterados, solução, estratégia de liberação, riscos e verificações estáticas. Aguardar feedback antes de novos ajustes.

## Aceite manual pelo desenvolvedor

- Abertura sem flashes ou cenas intermediárias indevidas.
- Navegação fluida e consistente, inclusive Masteries, sem carregamento ou reconstrução integral.
- Liberação de recursos exclusivos do Lobby e ausência de processamento desnecessário durante combate.
- Retorno correto ao Lobby, preservando funcionalidades e progressão.
- Ausência de crescimento cumulativo indevido de memória após partidas sucessivas.

Toda validação prática, inclusive memória e desempenho, é responsabilidade do desenvolvedor. Não declarar implementação ou validação concluída sem evidências.

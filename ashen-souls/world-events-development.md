# Ashen Souls — World Events: refatoração para eventos naturais

**14/12/2026 · Uma etapa de implementação · Estado: design aprovado; runtime pendente de atualização e aceite.**

## Objetivo
Remover World Event do sistema de cartas e tornar os quatro eventos exclusivamente naturais, reutilizando o World Event Director implementado em P10 na versão principal aberta por F5.

Referências: [World Events](world-events.md), [Roguelike Cards](roguelike-cards.md), [Run Progression](run-progression.md).

## Implementação — etapa única

- Retirar os quatro IDs de evento do catálogo, sorteador, resolução e UI de cartas; manter 47 cartas em seis categorias. Preservar pesos relativos das seis categorias (20/15/25/10/10/15; soma 95, normalização dinâmica), Soul Bar, pausa e demais efeitos. Preservar ícones de evento para o HUD.
- Adaptar o diretor existente: World Events são exclusivamente ocorrências naturais aleatórias durante Horde Phase, independentes da Soul Bar e das cartas. Máximo de uma ocorrência por Depth (trecho até o próximo chefe), incluindo o trecho inicial; máximo de uma repetição de tipo na run inteira (um tipo pode ocorrer duas vezes, os demais no máximo uma). Nenhum evento antes de 120 s ativos desde o início da run e da ocorrência das primeiras hordas. Baseline configurável: primeira Depth com tentativa única em [120, 180) s; Depths II–V mantêm 60–120 s; chances existentes 30/40/50/60/60%. Sortear apenas tipos elegíveis; se não houver candidato válido ou a tentativa falhar, descartar sem retry. Preservar bloqueio a partir de 180 s da Horde Phase, intervalo mínimo de 30 s e ausência de eventos durante chefes/transições/terminal. Contabilizar ocorrências quando o evento realmente inicia, inclusive se falhar ou for cancelado depois; resetar estado por run. Não consumir ocorrência por tentativa sem spawn. Usar RNG da run e relógio ativo, sem sorteio por frame.
- Manter Cursed Altar, Forgotten Treasure, Treasure Goblin e Abyssal Portal com seus objetivos, duração, recompensas, HUD, sprites/fallbacks e fluxo existentes. Não pausar por evento, não modificar hordas normais, não alterar E11/E08.1, economia ou saves. Ashes de eventos continuam alimentando a Soul Bar normalmente.
- Expor probabilidades, janela inicial e demais tempos no recurso de configuração existente, editável pelo Inspector. Reutilizar a entrada de diagnóstico do Hero Lab (separada das cartas), com a mesma lógica de execução e sem alterar progresso real; disparo manual de diagnóstico não pode vazar para runs normais.
- Trabalhar na versão principal Godot (F5), sem novo runner obrigatório, build/export, migração ou redesign. Preservar chaves existentes; novos textos localizados com fallback EN.

## Aceite focal
Validar com RNG/tempo controlados: 47 cartas e nenhuma de evento; ausência de eventos antes do aquecimento, em chefe/transição/pausa; sorteio natural com e sem ocorrência; no máximo uma ocorrência por Depth mesmo após falha; no máximo uma repetição global, nunca terceira ocorrência do mesmo tipo; reset em nova run. Confirmar os quatro eventos pelo Lab e uma ocorrência natural no fluxo real, HUD e recompensa única sem regressão de Soul Bar. Testes automatizados focados (até 30 s por execução quando aplicável), em perfil isolado. Não exigir jornada completa nem benchmark.

Entregar alterações prontas para F5, resumo curto de arquivos alterados, parâmetros, evidências, pendências e instruções de conferência. Aguardar aceite do desenvolvedor antes de avançar.

**Baseline de aquecimento:** 120 s ativos é uma escolha técnica inicial configurável, não um novo valor de balanceamento definitivo. As chances por Depth existentes não foram alteradas.

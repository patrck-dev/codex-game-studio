# Ofertas por grupo — 17/12/2026

**Código publicado na main; aceite in game pendente.** Commit: https://github.com/patrck-dev/ashen-souls/commit/90edb45362368be283503406be613e9933e09d66

## Implementação

- 48 IDs e seis categorias mantidos; grupo Recruitment (17) e Enhancement (31) exclusivos por oferta.
- Base configurável 30%/70%; preservar ajuste HAR-04 e Pact of Rebirth aplicados às chances relativas de Recruitment. Pesos internos e tiers inalterados. Corrigida documentação de pesos antigos para refletir Resource existente, sem alteração de valores no código.
- Garantia após duas Enhancement consecutivas; contador saturado, reset em Recruitment e nova instância de run. Reconsulta da oferta aberta não consome RNG nem contador. Diagnóstico direto de carta não gera oferta de grupo.
- Priorizar três IDs distintos; somente contratos elegíveis repetem para completar Recruitment. Se não houver três opções distintas e nenhum contrato, manter garantia pendente e usar Enhancement. Não gerar oferta parcial nem misturar.
- Preservar eleição de uma carta, IDs de oferta, reserva de spawn, fila, limiares, caps, efeitos e saves.

## Validação

Sete arquivos modificados em commit único; main confirmada. Revisão estática do fluxo e das referências. Modelo independente JavaScript: 3.072 combinações de subconjuntos representativos/contador e 400.000 ofertas simuladas (100.000 por fator); sem violações da separação, elegibilidade, duplicatas autorizadas ou garantia. Em fator neutro, frequência observada 45,587% vs 45,662% teórica; com fator 4, 66,336% vs 66,483%; com fator 0,75, 42,889% vs 42,929%; com Pact 1,40 e fator de exército neutro, 49,636% vs 49,612%. Modelo não executa GDScript nem mede FPS.

Testes adicionados/ajustados em tests/soul_choices.gd (modo --offer-groups sem abrir perfil), tests/relic_effects.gd e tests/soul_card_presentation.gd. Cobrem garantia, bloqueio, fallback, determinismo, reconsulta, seleção de contrato repetido, compatibilidade de pesos e fila. Godot indisponível no ambiente: compilação, execução dos testes, renderização e balanceamento em partida pendentes. Não houve edição de saves, migração ou benchmark do jogo. Gate: sincronizar checkout e validar no F5/Hero Lab; aguardar aceite.

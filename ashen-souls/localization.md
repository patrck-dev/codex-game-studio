# Ashen Souls — Localization 1.0

**12/12/2026 — Direção aprovada; implementação pendente.** Preparar desde a fundação. Inglês como idioma-base e fallback; PT-BR como idioma secundário de desenvolvimento.

| Idioma | Código de referência BCP 47 |
|---|---|
| English | en |
| Português (Brasil) | pt-BR |
| Español (España) | es-ES |
| Español (Latinoamérica) | es-419 |
| Français | fr |
| 简体中文 | zh-Hans |
| 繁體中文 | zh-Hant |
| Deutsch | de |
| Русский | ru |
| Italiano | it |
| Polski | pl |
| Türkçe | tr |

Mapear códigos aos locales efetivamente suportados pela versão de Godot em uso; validar fallback e diferenças entre espanhol e chinês. Externalizar todos os textos visíveis (UI, tutorial, nomes, descrições, cartas, eventos, relíquias, maestrias, heróis, inimigos, chefes e feedback) por chaves estáveis, por exemplo HERO_KNIGHT_NAME, CARD_METEOR_SHOWER_DESCRIPTION, UI_SOUL_AWAKENED. IDs de gameplay não dependem de idioma. Usar placeholders nomeados e regras de pluralização/formatação adequadas; evitar concatenação de frases. Não embutir textos em sprites/cartas. Fontes licenciadas com cobertura latina, cirílica e CJK, fallback e layout resiliente a expansão/quebra de texto. Seleção de idioma persistente e troca de UI conforme arquitetura; testar cada locale, ausência de glifos faltantes, clipping e chaves ausentes; tradução integral e revisão nativa ainda pendentes.


## P13 — Sequenciamento de localização (13/12/2026)

P12 aceita funcionalmente; P13.1 autorizada no ambiente isolado para consolidação das interfaces de metaprogressão. P13.1/P13.2 devem continuar usando chaves estáveis EN/PT-BR e fallback EN, sem textos visíveis embutidos; corrigir apenas chaves diretamente afetadas e preservar IDs/semântica/placeholders. A tradução integral dos 12 idiomas da tabela, revisão, mapeamento Godot de locales, cobertura de fontes/glifos, seleção persistente, formatação/pluralização, layouts expandidos e Settings ficam na P13.3 após estabilizar textos e componentes; evitar traduzir conteúdo provisório ou não especificado do Demon Lord. Não confundir cobertura de chaves/validação técnica com revisão nativa. P13.4 valida lacunas integradas. Apenas P13.1 autorizada; nenhuma migração real ou acesso a saves reais.


## P13.3 — Autorização de implementação integral (13/12/2026)

P13.1 e P13.2 aprovadas explicitamente pelo desenvolvedor. Somente P13.3 autorizada no playtest isolado. Completar os 12 idiomas da tabela, mapear locales à versão Godot instalada, manter inglês base/fallback e variantes espanhol/chinês distintas. Cobrir textos existentes por chaves estáveis, placeholders nomeados, plurais/formatação, sem alterar IDs de gameplay nem inventar conteúdo do Demon Lord. Fontes licenciadas latinas/cirílicas/CJK e fallback; validar cobertura automatizada de todos os catálogos, detectar chaves ausentes, placeholders incompatíveis e glifos, inspecionar cada locale em execução e aprofundar casos de expansão de texto. Seleção persistente e atualização da UI conforme arquitetura, preferências separadas da progressão. Tradução técnica não implica revisão por falantes nativos; registrar limites. Settings conforme [Display](display-rendering.md), gate conforme [Plano Operacional](operational-development-plan.md). Sem P13.4/P14, acesso a saves reais ou migração.


## P13.3 — Validação parcial e lacuna de tradução (13/12/2026)

Conforme resumo do Codex, 719 chaves catalogadas. EN e PT-BR 719/719; es-ES, es-419, fr, zh-Hans, zh-Hant, de, ru, it, pl, tr: 195/719 cada (27,1%). Total 3.388/8.628 entradas (39,3%), faltam 524 por locale, 5.240 no total. UI indica cobertura parcial; placeholders das traduções presentes sem erros relatados. Settings inspecionado renderizado nos 12 idiomas, incluindo CJK e cirílico; não equivale a inspeção integral das telas ou de todos os glifos. Sem revisão nativa. Aceite P13.3 bloqueado pela localização incompleta; completar catálogos em lotes internos, usar EN/PT-BR como referência e preservar variantes, sem cópias de fallback ou textos fictícios. Validar cobertura real, placeholders, plurais/formatação e renderização representativa das interfaces de metaprogressão/batalha após completar; registrar limitações e manter Settings já validado. Baseline 719, atualizar apenas se novas chaves legítimas forem encontradas, com cobertura em todos os locales. [Plano Operacional](operational-development-plan.md). P13.4/P14 não autorizadas, sem acesso a saves reais.


## Revisão de prioridade — Inglês durante o desenvolvimento (13/12/2026)

Por determinação do desenvolvedor, priorizar exclusivamente EN no desenvolvimento e na validação corrente para reduzir tokens e retrabalho. Esta decisão substitui a exigência de cobertura integral dos 12 idiomas no gate P13.3, sem cancelar os idiomas planejados. Preservar arquitetura, chaves, placeholders, fallback EN e catálogos existentes (EN/PT-BR 719/719; dez outros locales 195/719 na baseline relatada). Não gerar novas traduções, preencher lacunas artificialmente, apagar catálogos ou remover idiomas do seletor; indicar cobertura parcial quando pertinente. Novos textos e correções somente em EN com chaves estáveis. A tradução integral dos demais idiomas e a respectiva validação ficam para esforço dedicado após estabilização dos textos e antes do lançamento, mediante autorização própria. Não repetir auditorias multilíngues durante as etapas correntes. Gate P13.3 revisado para EN e Settings, reutilizando evidências anteriores; aguarda aceite explícito. [Plano Operacional](operational-development-plan.md). Sem migração real.


## Localização multilíngue — pendência fora do roadmap (13/12/2026)

O desenvolvedor esclareceu que a execução P13.3 já iniciada deve seguir sem interrupção. Preservar traduções adicionais eventualmente produzidas. A partir do próximo prompt, novos textos e validações de localização somente em EN; manter chaves, arquitetura, fallback, catálogos e seletor existentes. A conclusão dos demais idiomas fica como pendência final fora do roadmap P00–P14, para o desenvolvedor realizar em outro momento. Não criar etapa, prazo, obrigação pré-lançamento ou gate de tradução multilíngue no plano atual; a pendência não bloqueia o aceite P13/P14 nem 100% operacional. Esta decisão prevalece sobre a menção anterior a esforço pré-lançamento obrigatório. Nenhum aceite automático ou migração real autorizados.


## P13.3 — Validação final: baseline de 724 chaves (13/12/2026)

Conforme resumo do Codex, a execução corrente concluiu as 5.240 traduções pendentes, externalizou cinco textos e corrigiu nomes de maestrias em PT-BR. Os 12 idiomas da tabela têm 724/724 chaves (8.688 entradas). Auditoria relatada sem ausências, placeholders incompatíveis ou erros de pluralização; resolução Godot sem fallback inesperado e cobertura de glifos pelas fontes disponíveis. Heróis, cartas e baús inspecionados em 1280×720 nos 12 idiomas, sem clipping nas amostras. Validação técnica, sem revisão linguística nativa ou verificação independente. Playtest: `tools/playtest_p04.gd -- --stock-fixture`, `ASHEN_FIXTURE_ROOT` em pasta temporária vazia, selecionar idioma em Settings. Parecer favorável ao aceite P13.3; aguarda aprovação explícita.

Preservar a baseline multilíngue concluída. Por decisão anterior do desenvolvedor, daqui em diante novos textos e validações de localização exclusivamente em EN, com chaves estáveis e fallback EN. Atualização futura dos demais catálogos e revisão nativa ficam fora do roadmap P00–P14; não repetir auditorias multilíngues nem bloquear 100% operacional. P13.4/P14 não autorizadas; migração real bloqueada.


## Aceite P13.3 e política EN-only para P13.4 (13/12/2026)

P13.3 aprovada expressamente pelo desenvolvedor; baseline relatada de 724/724 chaves nos 12 idiomas preservada. P13.4 autorizada com novos textos e validações de localização exclusivamente EN, chaves estáveis, fallback EN e catálogos existentes intactos. Esta regra prevalece sobre requisitos históricos de EN/PT-BR ou cobertura integral para novos textos. Não repetir auditorias multilíngues, traduzir conteúdo novo ou remover idiomas do seletor. Manutenção futura e revisão linguística nativa dos demais idiomas permanecem fora do roadmap atual. [Plano Operacional](operational-development-plan.md). P14 e migração real não autorizadas.

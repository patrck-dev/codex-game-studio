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

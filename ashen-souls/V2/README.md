> **Entrada obrigatória para retomada:** [Development Hub](https://github.com/patrck-dev/ashen-souls-v2/blob/main/docs/development-hub.html). Consulte plano, diário e handoff atualizados antes de executar qualquer etapa.

# Ashen Souls V2 — Documentation Hub

**V2 é um novo projeto Godot independente**, desenvolvido em https://github.com/patrck-dev/ashen-souls-v2 . A V1 permanece preservada. O Codex tem acesso às pastas locais dos dois projetos; usar a pasta V2 já existente e copiar seletivamente, sem mover nem modificar arquivos da V1.

## Biblioteca V2

| Material | Arquivo | Função |
| --- | --- | --- |
| **GDD visual** | [gdd.html](gdd.html) | Panorama conciso de gameplay, mundo, 14 classes, cards, progressão, relíquias, Bestiary e produção |
| **Design técnico** | [design.md](design.md) | Especificação principal e decisões recentes, com regras e pendências |
| **Plano operacional V2** | [development-plan.md](https://github.com/patrck-dev/ashen-souls-v2/blob/main/docs/development-plan.md) | Etapas V2-00 a V2-13, gates e política de migração seletiva |
| **Protótipo de telas** | [screens.html](screens.html) | Exemplo interativo conceitual de interface e regras |
| **Guided Experience** | [guided-experience.html](guided-experience.html) | Sequência ilustrativa, sem motor ou combate real |

### Visualizar na web

- [GDD V2](https://patrck-dev.github.io/codex-game-studio/ashen-souls/V2/gdd.html)
- [Protótipo de telas](https://patrck-dev.github.io/codex-game-studio/ashen-souls/V2/screens.html)
- [Experiência guiada](https://patrck-dev.github.io/codex-game-studio/ashen-souls/V2/guided-experience.html)

Os HTMLs usam arquivos PNG existentes em `ashen-souls/visual-assets/`, `heroes/`, `mobs/` e `icons/` via caminhos relativos; não há cópias duplicadas de assets dentro da V2.

## Precedência e escopo

1. Decisões mais recentes do desenvolvedor.
2. [Design técnico](design.md) — regras do jogo; não inferir implementação de uma descrição.
3. [Plano V2](https://github.com/patrck-dev/ashen-souls-v2/blob/main/docs/development-plan.md) — sequência de desenvolvimento, gates e validação.
4. HTMLs — exemplos visuais e funcionais, não referência matemática nem runtime.
5. Legado V1 — apenas consulta e cópia seletiva.

**Decisões relevantes:** heróis autônomos reposicionáveis, até três classes únicas por partida, ataques básicos multi-alvo, regeneraçao leve de HP, ondas segmentadas e seleção de cartas entre ondas, energia por Essence, constelação e Collection incrementais, Bestiary e Hero/Global Mastery. Sem coleta de Ashes durante a batalha.

**Direção de interface Godot:** somente nodes e Containers nativos, Theme/StyleBoxFlat, assets existentes ou placeholders; diagramação e desempenho antes do acabamento. Os estilos elaborados deste GDD são comunicação de design e **não** autorizam adicionar UI decorativa ao runtime nesta etapa.

**Status:** especificações publicadas; execução V2-00 e aceite dependem de evidência do runtime local. Os HTMLs têm sintaxe JS validada, mas ainda não há prova de renderização completa em browser neste registro.

**Fonte única:** `ashen-souls-v2/docs/` mantém a documentação operacional vigente. Não manter cópias neste repositório.

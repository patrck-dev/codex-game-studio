# Ashen Souls · P02.3 — Integração e validação do Attribute Resolver

**Integração concluída e validada tecnicamente.** A Run e o Hero Lab usam o adaptador legado com o mesmo núcleo de resolução. A P02 aguarda playtest e aceite do desenvolvedor. A P03 não foi iniciada.

## Consumidores e caminhos de resolução

| Arquivos | O que mudou |
| --- | --- |
| `hero_loadout.gd`, `mastery_progress.gd`, `mastery_upgrade.gd` | A ficha resolve a partir da classe, raridade e IDs de origem. O resultado é materializado uma vez sob demanda e reaproveitado. Aplicar um perfil sobre uma ficha já resolvida cria outra ficha a partir das referências. Foram removidas a aritmética antiga de `HeroLoadout` e a escrita direta de parâmetros por `MasteryUpgrade`. |
| `tower.gd`, `game_session.gd`, `hero_lab.gd` | Torre resolve a partir da referência capturada no início da cena. O primeiro ajuste de uma torre nova e cheia inicializa também o HP atual. Reaplicações preservam HP corrente até o novo máximo e deixam o relógio em curso intacto. A Run aplica o drag pelo adaptador; o Lab conserva a configuração histórica de reposicionamento. A Run valida fichas e parâmetros antes de consumir reservas. |
| `arena_combat.gd`, `hero.gd`, `hero_skills.gd`, `hero_skill.gd`, `skill_visuals.gd` | Spawn usa os descritores resolvidos e copia básico/skill para cada entidade. Alcance, ATK e ritmo já resolvidos são lidos nos ataques e overlays. Blessing e Anthem recalculam só os campos condicionais quando a magnitude efetiva muda. Skill CDR preserva carga proporcional e o relógio do básico permanece separado. Invocações recebem o snapshot de HP e ATK capturado pelo consumidor no cast. |
| `attribute_resolver.gd`, `legacy_attribute_adapter.gd` | Operações compartilhadas de alcance, condições, recuperação de carga e herança. Conserva CDR bruto antes de combinar com o ajuste do Lab e aplicar o teto. A saída inválida gera diagnóstico e não publica ficha ou entidade parcial. |
| `session_screen.gd`, `hero_codex.gd`, `locale/*.po` | Uma ficha resolvida fornece HP e ATK por cartão. O Codex usa cooldown resolvido. Aviso en/pt-BR de ficha inválida. |
| `tests/hero_skills.gd`, `tests/reposition.gd`, `docs/TASKS.md` | Casos funcionais, paridade, estados e snapshots. A fixture de arraste aguarda a janela de percepção E11. Registro do gate de aceite. |

Sem caminho de resolução em sombra na produção. O comparativo foi executado fora do loop usando as ferramentas existentes. Permanecem no runtime a decisão de acumular ou substituir um status, os estados de HP e escudo, os relógios e o instante de captura de projéteis, áreas e golpes. Essa separação conserva a dinâmica de Anthem e as regras de cura, escudo, Twin Strike e Nature’s Grasp contra chefes.

## Evidências e resultados

Godot 4.7.2 headless. Importação e processos de teste em perfis temporários, com limite de 29 s por execução. Os testes de combate usaram 60 FPS fixos quando necessário para reproduzir as janelas da fixture.

| Verificação | Resultado |
| --- | --- |
| Importação e cena inicial | Código 0, `GODOT_SMOKE_OK`. |
| Resolver isolado | `GODOT_ATTRIBUTE_RESOLVER_OK`. 140 casos, 6.127 verificações, nenhuma divergência acima da tolerância. |
| Captura pelo caminho integrado | `tests/attribute_baseline.gd` comparado em leitura com o congelado. **4.432 valores/campos em sete seções, zero divergências, erro absoluto máximo 0.** SHA-256 da fixture mantido em `d9d43f6b8f9a67247f4dce63136b1c1352f10eef770ef67d1f54932d3a52a2cd`. |
| Básicos, skills e maestrias | `GODOT_HERO_SKILLS_OK`. 14 classes em Common/Rare/Epic e **56/56 efeitos focados**. Cada caso individual instanciou a ficha pelo resolver integrado, verificou os descritores da entidade e comparou a medida funcional antes/depois com a P02.1. Tolerâncias de 0,0001 para valores contínuos e 0,001 px para deslocamento. |
| Paridade e reconstrução | A mesma reserva e as mesmas maestrias produziram campos idênticos na Run e no Lab. ATK, alcance, cooldown de skill e atributos da torre foram conferidos nas entidades. Reaplicação não acumulou bônus nem curou a torre ferida. Ficha inválida foi recusada tanto na criação de uma unidade quanto antes de consumir a reserva da Run. |
| Relógios e snapshots | Testes verificaram ritmo de Anthem durante cooldown e após expiração, carga proporcional ao mudar CDR, ATK após remoção de Blessing, potência preservada em projétil, área e segundo hit de Twin Strike. Casos existentes cobriram escudos, cura, limites, summons e áreas sobrepostas. |
| Regressões | `GODOT_MASTERY_OK`, `GODOT_COMBAT_OK`, `GODOT_PROGRESSION_OK`, `GODOT_ENEMY_AI_OK`, `GODOT_HERO_ANIMATIONS_OK`, `GODOT_REPOSITION_OK`, `GODOT_CRYSTALS_OK` e `GODOT_SANCTUARY_OK`. |
| Persistência | Fixture da Run normal reabriu v3 com saldo e compras preservados. Hero Lab manteve íntegro o perfil isolado. `GODOT_TERMINAL_SAVE_OK` passou apenas com a ativação experimental explícita. Nenhum save real foi aberto ou migrado. |

Não houve divergência numérica identificada no resultado final. Na validação, a fixture de reposicionamento revelou que um único passo de 0,01 s não garante que o inimigo receba seu slot de percepção. O teste agora permite a janela de 0,20 s do próprio E11 e interrompe no primeiro dano. A IA e o arraste permaneceram com as mesmas regras. Uma execução intermediária também detectou uma inferência de tipo na soma de CDR de spawn, corrigida com tipo explícito antes das execuções finais. Os avisos de ficha rejeitada no teste são intencionais.

## Desempenho, rollback e playtest

O resolver é usado ao materializar uma ficha ou aplicar uma fonte relevante. Leituras por passo usam a ficha cacheada e os valores condicionais já calculados. A duração dos status e os clocks continuam avançando na simulação, sem resolver catálogos a cada quadro ou ataque. Não há novos nós, timers ou escrita no loop. A alocação de descritores por unidade e a resolução por troca de buff têm custo ainda não medido. A meta de desempenho da E11 permanece pendente.

Para rollback, reverter os pontos de integração desta etapa como um conjunto, preservando o núcleo isolado aprovado na P02.2, o JSON congelado e as alterações locais anteriores. Nenhuma configuração, migração ou ajuste de save é necessária para esse rollback de código.

Checklist de playtest do desenvolvedor, em perfil descartável quando houver gravação.

1. Lutar com o mesmo herói, raridade e maestrias na Run e no Hero Lab. Comparar ATK, HP, alcance e recargas.
2. Alternar Blessing e Anthem durante um cooldown básico; conferir o término natural do buff, a skill independente e um projétil ainda em voo.
3. Testar áreas de Druid/Alchemist, Twin Strike e invocações sob buff. Conferir potência capturada e continuar observando o recovery de 0,5 s.
4. Conferir HP e cadência da torre com maestrias, drag global, derrota com chefes simultâneos e retorno ao Santuário com save v3. Em stress controlado, comparar E11/E08.1 com as configurações conhecidas.

Playtest visual e medições de desempenho integradas não foram executados nesta entrega. A política aditiva futura, os caps futuros, o v4 de produção e a P03 continuam fora da ativação.

## Revisões consultadas

- [operational-development-plan.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/operational-development-plan.md) · `b1177b84c237e9f77707c6eb30fbb4fd1f078c96`
- [mastery-tree.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/mastery-tree.md) · `75b6026e6958a55e7f3ab7b7492fec3c78b2a65a`
- [p02-2-attribute-resolver-equivalencia-legada.md](https://github.com/patrck-dev/codex-game-studio/blob/main/ashen-souls/relatorios/p02-2-attribute-resolver-equivalencia-legada.md) · `7a44638e8c226f9a598eed974290302b6c4e1f2f`
- [Baseline congelado da P02.1](p02-1-baseline-equivalencia.json)

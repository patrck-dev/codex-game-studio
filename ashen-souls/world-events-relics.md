# Ashen Souls — World Events & Relics 1.0

**12/12/2026 — Direção aprovada; catálogo e implementação pendentes.** Eventos aleatórios surgem naturalmente na arena ou por cartas elegíveis; podem variar conforme progresso permanente. Invasões e chefes secretos são ideias futuras sem critérios definidos; não implementar ainda. Eventos devem gerar decisões, risco e oportunidade, não apenas recompensas gratuitas.

| Evento conceitual | Desafio | Recompensa candidata |
|---|---|---|
| Cursed Altar | Invoca inimigos até ser destruído/purificado | Hero Souls |
| Sealed Chest | Herói permanece próximo para abrir | Tesouro |
| Treasure Goblin | Perseguir goblin em fuga | Ashes/tesouro |
| Abyssal Portal | Invoca minichefe ou horda | Hero Souls |
| Fallen Hero | Resgatar espírito perdido | Herói |
| Sacred Shrine | Interagir com santuário | Buff temporário |
| Soul Prison | Libertar alma aprisionada | Recompensa a definir |
| Blood Moon | Ameaça temporariamente maior | Recompensas ampliadas |

Catálogo de cartas aprovado em [Roguelike Cards 1.2](roguelike-cards.md): Cursed Altar, Forgotten Treasure (Sealed Chest), Treasure Goblin e Abyssal Portal; peso-base de categoria 5, inelegíveis durante chefes ou conflito de evento. Permanecem desabilitadas até especificação e implementação dos eventos. Os demais exemplos são conceitos, não catálogo final nem regras de implementação. Definir spawn, elegibilidade, frequência, máximo simultâneo, duração, telegraph, sucesso/falha, cancelamento e recompensas. Reutilizar reposicionamento e combate existentes; não permitir eventos que travem a run. Recompensas devem ser únicas e rastreáveis. Limitar eventos simultâneos para evitar microgerenciamento excessivo.

## Relíquias
Relíquias podem ser descobertas exclusivamente nos baús de chefes de duas caveiras. Todo chefe principal concede um baú com 1 Soul Contract, Hero Souls e Ashes; somente o de duas caveiras pode também conter relíquia. Ver [Run Progression 1.1](run-progression.md) e [Boss System 1.0](boss-system.md). Baú de duas caveiras concede Rare Contract garantido; relíquia, se obtida, registrada na confirmação da recompensa, sem equipar automaticamente na partida em curso. Coleção permanente na aba Relics; equipar antes da partida, inicialmente 1 slot, até 4 via Mastery Tree. Relíquias equipadas têm efeito ao longo da run, podendo favorecer heróis, torre ou alterar o desafio dos inimigos/chefes. Evitar redundância com upgrades puramente cumulativos: priorizar sinergias e escolhas de composição. Não aplicar status negativos removidos no runtime dos comuns; futuros efeitos de enfraquecimento devem respeitar o contrato Lightweight ou ser objeto de especificação separada.
Exemplos candidatos: Ashen Chalice (cura), Crown of the Fallen (HP torre), Heart of the Phoenix (proteção fatal), Demon Hunter's Sigil (dano a chefes), Forgotten Hourglass (reposicionamento), Soulbound Ring (XP), Black Iron Idol (dano recebido), Ancient Grimoire (habilidades de cartas). Não fixar valores, raridades, drop rates, regras de duplicatas ou quantidade total sem aprovação. Definir persistência e recompensa em abandono/crash.
Aceite futuro: evento resolve uma vez, baú de chefe gera recompensa válida, coleção persiste, slots respeitam upgrades, equipamento pré-run validado, efeitos reais testados, ausência de duplicação e de alterações de save no Hero Lab.

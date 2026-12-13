# Ashen Souls — Combat Indicators Visual Assets 1.0

**13/12/2026 — Categoria 06 do roadmap visual.** Produção gráfica recebida e encerrada para esta categoria. Este registro consolida a direção visual e as notas de implementação futura; não autoriza alteração de mecânicas nem comprova integração ao runtime.

## 1. Inventário recebido

| Grupo | Material de origem | Conteúdo |
|---|---|---|
| Progressão dos heróis | Animações de progressão dos heróis.zip | Level Up, Level 5 Aura, Soul Awakening, Reincarnation; ver [Hero Progression Visual Effects](hero-progression-visual-assets.md) |
| Cursores | Cursores.zip | Normal (prata/marfim), Selection (laranja), Targeting (mira central), Invalid (vermelho com X) |
| Universal Shadow | Universal Shadow.zip | Biblioteca de variantes de sombras de contato, predominantemente elípticas, com diferentes formas e intensidades visíveis na referência |
| Hero Selection | Hero Selection.zip | Biblioteca de variantes de marcadores geométricos de seleção, incluindo anéis elípticos, segmentos e cantos |

Universal Shadow e Hero Selection foram entregues com PNG e fonte Aseprite segundo o desenvolvedor; referências visuais anexadas à conversa. Nesta revisão, por solicitação explícita, não abrir, reprocessar, recortar ou validar os ZIPs. As imagens mostram múltiplas alternativas, não um único sprite por conjunto como no prompt inicial. Não fixar quantidade, dimensões nativas, grid, transparência, margens ou variante final sem conferência posterior. Cursores: padrão originalmente proposto 32×32 por sprite, quatro estados; dimensão efetiva e hotspots ainda a validar nos originais. O registro anterior dos cursores na conversa é incorporado aqui ao repositório.

## 2. Uso e reutilização

- **Universal Shadow:** escolher a variante de contato mais discreta em composição real; priorizar elipse neutra, escala e opacidade ajustáveis por tipo de entidade. Compartilhar textura para heróis, chefes e objetos/eventos quando necessário. Não duplicar sombras já incorporadas à arte. Verificar solução existente antes de substituir. Inimigos comuns: aplicação condicionada a benchmark direcionado, preservando E11/E08.1 e meta de 500 comuns a 60 FPS.
- **Hero Selection:** escolher variante fina, vazada e segmentada, distinguível da aura dourada de nível 5. Marcadores preenchidos são alternativas visuais, não indicação obrigatória de área. Mostrar somente quando aplicável; alinhar ao ponto de apoio no chão, sem alterar hitbox, alcance ou posição lógica. Reutilizar marcador para destino válido de reposicionamento, com expansão/dissipação breve proposta. Remover seleção quando a entidade morrer ou deixar de ser elegível.
- **Cursores:** preferir cursor nativo da Godot; Normal para navegação, Selection para elementos interativos elegíveis, Targeting para mira/posicionamento, Invalid para ação inválida. Hotspots de ponteiros na ponta, consistentes entre estados; mira no centro real. Validar escala e contraste. Não usar cursor como único feedback de invalidez.

## 3. Indicadores nativos — especificação visual proposta

| Elemento | Solução | Token de cor proposto |
|---|---|---|
| Seleção | Hero Selection, modulação e contorno legível | #ED8A43 |
| Destino de reposicionamento | Reutilizar marcador, animação breve | #ED8A43 |
| Alcance | Geometria correspondente ao alcance efetivo | #D5D1C9 |
| Mira ofensiva do jogador | Contorno e preenchimento translúcido da área real | #E08B43 |
| Mira de suporte | Contorno e preenchimento translúcido, distinto da ofensiva | #92AD90 |
| Posição inválida | Geometria + cursor Invalid; diferenciação de forma | #C76860 |
| Perigo de chefes | Telegráfico conforme área e duração efetivas da habilidade | #C76860 |
| Aviso de spawn | Círculo pulsante conforme regra de evento | #C76860 (proposta) |
| Interação de eventos | Contorno discreto, geometria real da área aprovada | #E8C477 |
| Marcador de objetivo | Reutilizar ícone oficial compatível quando necessário | #E8C477 |

Cores são propostas a validar; não depender exclusivamente de cor, diferenciar contorno, segmentação, preenchimento e pulsação. Evitar sobreposição confusa entre seleção, aura, mira e perigo. Geometria derivada dos parâmetros reais, não da dimensão do PNG. Não criar raio universal de interação: 65 px é exclusivo do Forgotten Treasure conforme [World Events Visual Assets](world-events-visual-assets.md). Preservar regras de reposicionamento e recovery de 0,5 s; sem novos territórios, retorno obrigatório à torre, efeitos de status ou mecânicas.

## 4. Gate e pendências

- [x] Quatro efeitos de progressão recebidos.
- [x] Quatro tipos de cursor recebidos.
- [x] Conjuntos Universal Shadow e Hero Selection recebidos.
- [x] Notas de reutilização e indicadores nativos consolidadas.
- [ ] Conferência técnica dos originais, seleção de variantes finais, recortes e hotspots.
- [ ] Organização/publicação dos binários e manifesto; fontes Aseprite preservadas.
- [ ] Integração autorizada e testes direcionados de legibilidade nos cinco biomas, alinhamento, consistência com alcance/áreas reais e desempenho.

**Status:** produção gráfica da Categoria 06 concluída; validação final, arquivamento e implementação pendentes. Próxima categoria artística: 07 — Mastery Tree e progressão permanente, mediante autorização do desenvolvedor. Não avançar automaticamente.

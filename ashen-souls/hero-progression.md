# Ashen Souls — Hero Leveling, Soul Awakening & Soul Mastery 1.0

**12/12/2026 — Direção aprovada; implementação pendente.** Hero Souls (Almas de Herói) é o recurso universal das melhorias individuais, distinto de Ashes e do estado Soul Awakening. [Catálogo anterior de 56 maestrias](hero-masteries.md) é baseline para revisão, não especificação da nova topologia.

## Evolução durante a run
Todos os heróis reencarnam no nível 1, com atributos de classe/tier e melhorias permanentes já adquiridas. Cada unidade ganha XP conforme elimina monstros/participa do combate; níveis 2–5 concedem bônus configuráveis de HP máximo, dano e velocidade de movimento, restaurando HP integralmente ao subir de nível. Nível 5 é máximo inicial e recebe aura espiritual visível. XP é temporário e individual por unidade, mesmo em duplicatas. Regra de crédito de XP deve contemplar suporte (Cleric/Bard), invocações, áreas, torre e cartas; fórmula/curva, participação e valores de bônus a definir; evitar atribuir exclusivamente ao golpe final.

## Soul Awakening
Ao atingir nível 5 pela primeira vez, despertar permanentemente a alma da classe (não raridade ou instância). A classe passa de Slumbering Soul (Alma Adormecida) para Awakened Soul (Alma Desperta). Despertar idempotente, independente de novos níveis 5 da mesma classe. O herói continua começando no nível 1 nas futuras runs. Persistência em derrota normal é direção de metaprogressão; detalhes de abandono/crash a especificar.

## Heroes e melhorias
Mastery Tree deixa de conter qualquer melhoria individual por classe. Heroes mostra galeria, atributos, habilidades, estado da alma e ficha do herói; ao selecionar alma desperta, exibir 5–10 melhorias possíveis, com custo em Hero Souls, descrição, efeito, pré-requisitos e aquisição. Alma adormecida não compra. Melhorias globais de heróis continuam na Mastery Tree. Melhorias individuais podem incluir atributos, habilidades e passivas. Aquisição permanente, aplicada desde reencarnação, sem repetir compras ou exigir novo despertar. Preservar a regra de progressão sequencial de melhorias se compatível; dependências específicas e custo em Hero Souls serão definidos em novo catálogo, sem importar automaticamente a antiga moeda ou gates entre tiers.
As 56 melhorias existentes (4 por classe, sete revisadas na E10) são ponto de partida a aproveitar, revisar e ampliar para 5–10 por classe. Preservar IDs/efeitos adquiridos ou mapeamento explícito, sem apagar progresso, cobrar duas vezes ou aplicar efeito em duplicidade. Definir política para melhorias legadas compradas sem despertar antes de executar migração; não exigir pagamento retroativo. Não confundir nível 1–5 com tier fixo T1–T3. ATK SPD e Skill CDR permanecem independentes. Não reintroduzir status negativos dos comuns.

## Aceite futuro
Nível 1 ao reencarnar, XP individual, evolução única por limiar, cura integral, nível máximo/aura, despertar persistente por classe, ficha com bloqueio, compra atômica com Hero Souls, efeito real no gameplay, remoção de nós individuais da árvore global, saves migrados sem duplicação. Hero Lab usa mesmos resolvers mas não concede recursos/despertares reais.

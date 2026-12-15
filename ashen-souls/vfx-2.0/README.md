# VFX 2.0 — uso em Ashen Souls

A pasta preserva a galeria original de sprites. A integração usa derivados em `assets/runtime/vfx/<classe>/` e configura recortes, FPS, origem, escala e eventos nos Resources de ação. A arte não define a área de dano.

| Classe | Básico | Skill |
| --- | --- | --- |
| Knight | Sem spritesheet próprio | knight/sonic-boom.png |
| Archer | archer/arrow.png | archer/arrow-rain.png |
| Mage | Sem spritesheet próprio | mage/arcane-bolt-flight.png, mage/arcane-bolt-impact.png |
| Assassin | Sem spritesheet próprio | assassin/dagger-slash.png, assassin/quickdraw-slash.png |
| Guardian | Sem spritesheet próprio | guardian/ground-slam.png, guardian/energy-shield.png |
| Barbarian | Sem spritesheet próprio | Sem spritesheet próprio |
| Cleric | cleric/holy-cast.png | cleric/sanctuary.png, cleric/buff-arrow.png, cleric/heal-plus.png |
| Firemage | firemage/fireball-flight.png, firemage/fireball-impact-2.png | firemage/fire-nova.png |
| Bard | bard/shock-cone.png | bard/emp-pulse.png, bard/buff-arrow.png |
| Paladin | Sem spritesheet próprio | paladin/thunderclap.png, paladin/shield-bubble.png |
| Lancer | Sem spritesheet próprio | lancer/rapier-flurry.png |
| Druid | druid/thorn-wall.png | druid/vine-snare.png |
| Necromancer | necromancer/magic-hit.png | necromancer/necro-summon-circle.png |
| Alchemist | alchemist/flask-attack.png, alchemist/acid-splash.png | alchemist/flask-skill.png, alchemist/poison-cloud.png |

Os nomes acima são caminhos relativos ao diretório runtime de VFX. Alguns efeitos usam animação do herói ou apresentação procedural. A ordenação de chão usa o pivô inferior. A nuvem do Alchemist fica à frente dos inimigos e é recortada pela torre quando seu pivô está atrás da base dela.

[Básicos](../hero-basic-attacks.html) · [Skills](../hero-skills.html) · [Animações](../hero-animations.md)

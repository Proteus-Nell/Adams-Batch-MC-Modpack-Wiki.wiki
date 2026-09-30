# Monkey

<small>[Ascension](Ascension) &rsaquo; [Races](Ascension-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `ascension:monkey` |
| **Stage** | <span class="stage stage-starting">Starting</span> |
| **Difficulty** | Easy |
| **Alignment** | Default |
| **Aura** | 300 - 300 |
| **Magicule** | 700 - 700 |
| **Health bonus** | -8 |
| **Spiritual health bonus** | -16 |
| **Attack damage bonus** | -0.5 |
| **Movement speed bonus** | -0.02 |

</div>

> A clever, nimble beast brimming with potential.

## Evolution

- **Evolves into:** [Monkey Warrior](Monkey-Warrior-(Ascension))
- **Default evolution:** [Monkey Warrior](Monkey-Warrior-(Ascension))
- **On awakening (True Demon Lord / True Hero):** [Monkey Warrior](Monkey-Warrior-(Ascension))
- **During the Harvest Festival:** [Monkey Warrior](Monkey-Warrior-(Ascension))

### Evolution tree

```mermaid
flowchart LR
  r0["Divine King"]
  r1["Monkey"]
  r2["Monkey King"]
  r3["Monkey Martial Artist"]
  r4["Monkey Warrior"]
  r5["Sun Wukong"]
  r0 --> r5
  r1 --> r4
  r2 --> r0
  r3 --> r2
  r4 --> r3
```

## Learnable skills

This race can learn these skills through training.

- ![](assets/icons/tensura/skill/physical_attack_resistance.png) [Physical Attack Resistance](Physical-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/danger_sense.png) [Danger Sense](Danger-Sense-(Tensura-Reincarnated))
- ![](assets/icons/ascension/skill/intimidating_roar.png) [Intimidating Roar](Intimidating-Roar-(Ascension))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | -0.15 | add |
| Scale | size | add |
| Max Health | max HP | add |
| Max Spiritual Health | max spiritual HP | add |
| Attack Damage | attack | add |
| Attack Speed | attack speed | add |
| Knockback Resistance | knockback resistance | add |
| Movement Speed | movement speed | add |
| Swim Speed Multiplier | swim speed | add |

## Stats (config defaults)

Set in [`config/tensura/race/goblin_config.toml`](Tensura-Reincarnated-config-goblin_config).

| Option | Default | Description |
|---|---|---|
| `Goblin.minAura` | 300 | Minimal aura. |
| `Goblin.maxAura` | 300 | Maximum aura. |
| `Goblin.minMagicule` | 700 | Minimal magicule. |
| `Goblin.maxMagicule` | 700 | Maximum magicule. |
| `Goblin.size` | -0.25 | Bonus Size. |
| `Goblin.maxHealth` | -8 | Bonus Max Health. |
| `Goblin.maxSpiritualHealth` | -16 | Bonus Max Spiritual Health. |
| `Goblin.attack` | -0.5 | Bonus Attack Damage. |
| `Goblin.attackSpeed` | -0.5 | Bonus Attack Speed. |
| `Goblin.knockbackResistance` | 0 | Bonus Knockback Resistance. |
| `Goblin.movementSpeed` | -0.02 | Bonus Movement Speed. |
| `Goblin.swimSpeed` | -0.2 | Bonus Swimming Speed Multiplier. |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/monkey/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/monkey/)</sub>

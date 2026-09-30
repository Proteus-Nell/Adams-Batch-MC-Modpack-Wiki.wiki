# Frog

<small>[Ascension](Ascension) &rsaquo; [Races](Ascension-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `ascension:frog` |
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

> A small amphibian with a knack for water and poison. The first step.

## Evolution

- **Evolves into:** [Giant Frog](Giant-Frog-(Ascension))
- **Default evolution:** [Giant Frog](Giant-Frog-(Ascension))
- **On awakening (True Demon Lord / True Hero):** [Giant Frog](Giant-Frog-(Ascension))
- **During the Harvest Festival:** [Giant Frog](Giant-Frog-(Ascension))

### Evolution tree

```mermaid
flowchart LR
  r0["Bog Ancient"]
  r1["Frog"]
  r2["Frog Monarch"]
  r3["Giant Frog"]
  r4["Poison Toad"]
  r5["Swamp Sovereign"]
  r6["Venom Lord"]
  r0 --> r2
  r1 --> r3
  r3 --> r4
  r4 --> r5
  r5 --> r0
  r5 --> r6
  r6 --> r2
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/water_breathing.png) [Water Breathing](Water-Breathing-(Tensura-Reincarnated))

## Learnable skills

This race can learn these skills through training.

- ![](assets/icons/tensura/skill/poison_resistance.png) [Poison Resistance](Poison-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/water_current_control.png) [Water Current Control](Water-Current-Control-(Tensura-Reincarnated))
- ![](assets/icons/ascension/skill/toxic_skin.png) [Toxic Skin](Toxic-Skin-(Ascension))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | -0.3 | add |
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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/frog/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/frog/)</sub>

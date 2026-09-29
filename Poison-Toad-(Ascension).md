# Poison Toad

<small>[Ascension](Ascension) &rsaquo; [Races](Ascension-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `ascension:poison_toad` |
| **Difficulty** | Intermediate |
| **Alignment** | Default |
| **Aura** | 300 - 300 |
| **Magicule** | 700 - 700 |
| **Health bonus** | -8 |
| **Spiritual health bonus** | -16 |
| **Attack damage bonus** | -0.5 |
| **Movement speed bonus** | -0.02 |

</div>

> A toad whose body secretes lethal venom.

## Evolution

- **Evolves from:** [Giant Frog](Giant-Frog-(Ascension))
- **Evolves into:** [Swamp Sovereign](Swamp-Sovereign-(Ascension))
- **Default evolution:** [Swamp Sovereign](Swamp-Sovereign-(Ascension))
- **On awakening (True Demon Lord / True Hero):** [Swamp Sovereign](Swamp-Sovereign-(Ascension))
- **During the Harvest Festival:** [Swamp Sovereign](Swamp-Sovereign-(Ascension))

### Requirements to evolve into Poison Toad

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Reach Existence Points of 250,000 | 100% |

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

- ![](assets/icons/tensura/skill/poisonous_breath.png) [Poisonous Breath](Poisonous-Breath-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/giantification.png) [Giantification](Giantification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/water_breathing.png) [Water Breathing](Water-Breathing-(Tensura-Reincarnated))

## Learnable skills

This race can learn these skills through training.

- ![](assets/icons/tensura/skill/poison_nullification.png) [Poison Nullification](Poison-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/physical_attack_resistance.png) [Physical Attack Resistance](Physical-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/poison_resistance.png) [Poison Resistance](Poison-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/water_current_control.png) [Water Current Control](Water-Current-Control-(Tensura-Reincarnated))
- ![](assets/icons/ascension/skill/toxic_skin.png) [Toxic Skin](Toxic-Skin-(Ascension))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | -0.15 | add |
| Scale | -0.2 | add |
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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/poison-toad/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/poison-toad/)</sub>

# Gauth

<small>[Ascension](Ascension) &rsaquo; [Races](Ascension-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `ascension:gauth` |
| **Stage** | <span class="stage stage-in-between">In-between</span> |
| **Difficulty** | Extreme |
| **Alignment** | Majin |
| **Aura** | 300 - 300 |
| **Magicule** | 700 - 700 |
| **Health bonus** | -8 |
| **Spiritual health bonus** | -16 |
| **Attack damage bonus** | -0.5 |
| **Movement speed bonus** | -0.02 |

</div>

> A lesser beholder of armored body and unraveling eyestalks.

## Evolution

- **Evolves from:** [Mindwitness](Mindwitness-(Ascension))
- **Evolves into:** [Beholder](Beholder-(Ascension))
- **Default evolution:** [Beholder](Beholder-(Ascension))
- **On awakening (True Demon Lord / True Hero):** [Beholder](Beholder-(Ascension))
- **During the Harvest Festival:** [Beholder](Beholder-(Ascension))

### Requirements to evolve into Gauth

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Reach Existence Points of 800,000 | 50% |
| True Demon Lord | 50% |

### Evolution tree

```mermaid
flowchart LR
  r0["Beholder"]
  r1["Death Tyrant"]
  r2["Gauth"]
  r3["Gazer"]
  r4["Mindwitness"]
  r5["Spectator"]
  r0 --> r1
  r2 --> r0
  r3 --> r5
  r4 --> r2
  r5 --> r4
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/body_armor.png) [Body Armor](Body-Armor-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/possession.png) [Possession](Possession-(Tensura-Reincarnated-abilitie))
- ![](assets/icons/tensura/skill/charm.png) [Charm](Charm-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/drain.png) [Drain](Drain-(Tensura-Reincarnated))

## Learnable skills

This race can learn these skills through training.

- ![](assets/icons/tensura/skill/magic_nullification.png) [Magic Nullification](Magic-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/spiritual_attack_nullification.png) [Spiritual Attack Nullification](Spiritual-Attack-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/mortal_fear.png) [Mortal Fear](Mortal-Fear-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_jamming.png) [Magic Jamming](Magic-Jamming-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/thought_acceleration.png) [Thought Acceleration](Thought-Acceleration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/analytical_appraisal.png) [Analytical Appraisal](Analytical-Appraisal-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/abnormal_condition_resistance.png) [Abnormal Condition Resistance](Abnormal-Condition-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_sense.png) [Magic Sense](Magic-Sense-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/danger_sense.png) [Danger Sense](Danger-Sense-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/spiritual_attack_resistance.png) [Spiritual Attack Resistance](Spiritual-Attack-Resistance-(Tensura-Reincarnated))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0.4 | add |
| Scale | 0.25 | add |
| Scale | 0.05 | add |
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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/gauth/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/gauth/)</sub>

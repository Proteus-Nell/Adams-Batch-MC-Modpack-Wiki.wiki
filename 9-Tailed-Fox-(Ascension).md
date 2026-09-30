# 9 Tailed Fox

<small>[Ascension](Ascension) &rsaquo; [Races](Ascension-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `ascension:nine_tail_fox` |
| **Stage** | <span class="stage stage-in-between">In-between</span> |
| **Difficulty** | Extreme |
| **Alignment** | Default |
| **Aura** | 1,500 - 2,500 |
| **Magicule** | 300 - 600 |
| **Health bonus** | 2 |
| **Spiritual health bonus** | 10 |
| **Attack damage bonus** | 0 |
| **Movement speed bonus** | 0.05 |

</div>

> The legendary nine-tailed fox — a true hero of fox-kind.

## Evolution

- **Evolves from:** [6 Tailed Fox](6-Tailed-Fox-(Ascension))
- **Evolves into:** [Divine Kitsune](Divine-Kitsune-(Ascension))
- **Default evolution:** [Divine Kitsune](Divine-Kitsune-(Ascension))
- **On awakening (True Demon Lord / True Hero):** [Divine Kitsune](Divine-Kitsune-(Ascension))
- **During the Harvest Festival:** [Divine Kitsune](Divine-Kitsune-(Ascension))

### Requirements to evolve into 9 Tailed Fox

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Reach Existence Points of 900,000 | 50% |
| Consume 5 of [Elemental Essence](Elemental-Essence-(Tensura-Reincarnated)) | 50% |

### Evolution tree

```mermaid
flowchart LR
  r0["Divine Kitsune"]
  r1["Kitsune"]
  r2["9 Tailed Fox"]
  r3["6 Tailed Fox"]
  r4["3 Tailed Fox"]
  r1 --> r4
  r2 --> r0
  r3 --> r2
  r4 --> r3
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/light_transform.png) [Light Transform](Light-Transform-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/divine_ki_release.png) [Divine Ki Release](Divine-Ki-Release-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/charm.png) [Charm](Charm-(Tensura-Reincarnated))
- ![](assets/icons/ascension/skill/sharpened_claws.png) [Sharpened Claws](Sharpened-Claws-(Ascension))

## Learnable skills

This race can learn these skills through training.

- ![](assets/icons/tensura/skill/infinite_regeneration.png) [Infinite Regeneration](Infinite-Regeneration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/majesty.png) [Majesty](Majesty-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_nullification.png) [Magic Nullification](Magic-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/holy_attack_nullification.png) [Holy Attack Nullification](Holy-Attack-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/ultraspeed_regeneration.png) [Ultraspeed Regeneration](Ultraspeed-Regeneration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/spatial_motion.png) [Spatial Motion](Spatial-Motion-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/thought_acceleration.png) [Thought Acceleration](Thought-Acceleration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/sacred_haki.png) [Sacred Haki](Sacred-Haki-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/flame_attack_nullification.png) [Flame Attack Nullification](Flame-Attack-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/holy_attack_resistance.png) [Holy Attack Resistance](Holy-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/mana_manipulation.png) [Mana Manipulation](Mana-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/snake_eye.png) [Snake Eye](Snake-Eye-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_resistance.png) [Magic Resistance](Magic-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_sense.png) [Magic Sense](Magic-Sense-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/danger_sense.png) [Danger Sense](Danger-Sense-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/farsight.png) [Farsight](Farsight-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/flame_attack_resistance.png) [Flame Attack Resistance](Flame-Attack-Resistance-(Tensura-Reincarnated))

## Traits

- Divine

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0.2 | add |
| Scale | 0.1 | add |
| Scale | 0 | add |
| Scale | -0.1 | add |
| Scale | size | add |
| Max Health | max HP | add |
| Max Spiritual Health | max spiritual HP | add |
| Attack Damage | attack | add |
| Attack Speed | attack speed | add |
| Knockback Resistance | knockback resistance | add |
| Movement Speed | movement speed | add |
| Swim Speed Multiplier | swim speed | add |

## Stats (config defaults)

Set in [`config/tensura/race/beastfolk_config.toml`](Tensura-Reincarnated-config-beastfolk_config).

| Option | Default | Description |
|---|---|---|
| `Beastfolk.minAura` | 1,500 | Minimal aura. |
| `Beastfolk.maxAura` | 2,500 | Maximum aura. |
| `Beastfolk.minMagicule` | 300 | Minimal magicule. |
| `Beastfolk.maxMagicule` | 600 | Maximum magicule. |
| `Beastfolk.size` | 0 | Bonus Size. |
| `Beastfolk.maxHealth` | 2 | Bonus Max Health. |
| `Beastfolk.maxSpiritualHealth` | 10 | Bonus Max Spiritual Health. |
| `Beastfolk.attack` | 0 | Bonus Attack Damage. |
| `Beastfolk.attackSpeed` | 0.1 | Bonus Attack Speed. |
| `Beastfolk.knockbackResistance` | 0 | Bonus Knockback Resistance. |
| `Beastfolk.movementSpeed` | 0.05 | Bonus Movement Speed. |
| `Beastfolk.swimSpeed` | 0.5 | Bonus Swimming Speed Multiplier. |

## Tags

`tensura:races/divine`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/nine-tail-fox/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/nine-tail-fox/)</sub>

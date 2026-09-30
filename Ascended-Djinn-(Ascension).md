# Ascended Djinn

<small>[Ascension](Ascension) &rsaquo; [Races](Ascension-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `ascension:ascended_djinn` |
| **Stage** | <span class="stage stage-in-between">In-between</span> |
| **Difficulty** | Extreme |
| **Alignment** | Holy |
| **Aura** | 300 - 300 |
| **Magicule** | 700 - 700 |
| **Health bonus** | -8 |
| **Spiritual health bonus** | -16 |
| **Attack damage bonus** | -0.5 |
| **Movement speed bonus** | -0.02 |

</div>

> A djinn crossed into divinity, commanding the laws of the world.

## Evolution

- **Evolves from:** [Primordial Djinn](Primordial-Djinn-(Ascension))
- **Evolves into:** [Sovereign Djinn](Sovereign-Djinn-(Ascension))
- **Default evolution:** [Sovereign Djinn](Sovereign-Djinn-(Ascension))
- **On awakening (True Demon Lord / True Hero):** [Sovereign Djinn](Sovereign-Djinn-(Ascension))
- **During the Harvest Festival:** [Sovereign Djinn](Sovereign-Djinn-(Ascension))

### Requirements to evolve into Ascended Djinn

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Reach Existence Points of 1,200,000 | 50% |
| Consume 15 of [Daemon Essence](Daemon-Essence-(Tensura-Reincarnated)) | 50% |

### Evolution tree

```mermaid
flowchart LR
  r0["Ascended Djinn"]
  r1["Infinite Djinn"]
  r2["Omniversal Djinn"]
  r3["Phantom Djinn"]
  r4["Primordial Djinn"]
  r5["Royal Djinn"]
  r6["Sovereign Djinn"]
  r7["Trickster Djinn"]
  r8["Whisper Djinn"]
  r9["Wishbound Djinn"]
  r0 --> r6
  r1 --> r2
  r3 --> r5
  r4 --> r0
  r5 --> r9
  r6 --> r1
  r7 --> r3
  r8 --> r7
  r9 --> r4
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/titanification.png) [Titanification](Titanification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/light_transform.png) [Light Transform](Light-Transform-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/divine_ki_release.png) [Divine Ki Release](Divine-Ki-Release-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/body_armor.png) [Body Armor](Body-Armor-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/charm.png) [Charm](Charm-(Tensura-Reincarnated))

## Learnable skills

This race can learn these skills through training.

- ![](assets/icons/tensura/skill/infinite_regeneration.png) [Infinite Regeneration](Infinite-Regeneration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/law_manipulation.png) [Law Manipulation](Law-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/hero_haki.png) [Hero Haki](Hero-Haki-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/mortal_fear.png) [Mortal Fear](Mortal-Fear-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/holy_attack_nullification.png) [Holy Attack Nullification](Holy-Attack-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/ultraspeed_regeneration.png) [Ultraspeed Regeneration](Ultraspeed-Regeneration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/multilayer_barrier.png) [Multilayer Barrier](Multilayer-Barrier-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_nullification.png) [Magic Nullification](Magic-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/thought_acceleration.png) [Thought Acceleration](Thought-Acceleration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/sacred_haki.png) [Sacred Haki](Sacred-Haki-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/holy_attack_resistance.png) [Holy Attack Resistance](Holy-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/flame_attack_resistance.png) [Flame Attack Resistance](Flame-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/snake_eye.png) [Snake Eye](Snake-Eye-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/spatial_motion.png) [Spatial Motion](Spatial-Motion-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/spatial_attack_resistance.png) [Spatial Attack Resistance](Spatial-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/mana_manipulation.png) [Mana Manipulation](Mana-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_sense.png) [Magic Sense](Magic-Sense-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/danger_sense.png) [Danger Sense](Danger-Sense-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/farsight.png) [Farsight](Farsight-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_resistance.png) [Magic Resistance](Magic-Resistance-(Tensura-Reincarnated))

## Traits

- Divine

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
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

## Tags

`tensura:races/divine`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/ascended-djinn/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/ascended-djinn/)</sub>

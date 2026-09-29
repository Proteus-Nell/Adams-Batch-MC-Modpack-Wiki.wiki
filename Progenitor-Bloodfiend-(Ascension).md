# Progenitor Bloodfiend

<small>[Ascension](Ascension) &rsaquo; [Races](Ascension-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `ascension:progenitor_bloodfiend` |
| **Difficulty** | Extreme |
| **Alignment** | Default |
| **Aura** | 300 - 300 |
| **Magicule** | 700 - 700 |
| **Health bonus** | -8 |
| **Spiritual health bonus** | -16 |
| **Attack damage bonus** | -0.5 |
| **Movement speed bonus** | -0.02 |

</div>

> The first and most terrible of all bloodfiends — its will rewrites the laws of death.

## Evolution

- **Evolves from:** [Elder Bloodfiend](Elder-Bloodfiend-(Ascension))

### Requirements to evolve into Progenitor Bloodfiend

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Reach Existence Points of 1,000,000 | 50% |
| Consume 10 of [Daemon Essence](Daemon-Essence-(Tensura-Reincarnated)) | 50% |

### Evolution tree

```mermaid
flowchart LR
  r0["Blood Noble"]
  r1["Elder Bloodfiend"]
  r2["Fledgling Bloodfiend"]
  r3["Kindred Bloodfiend"]
  r4["Progenitor Bloodfiend"]
  r0 --> r1
  r1 --> r4
  r2 --> r3
  r3 --> r0
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/titanification.png) [Titanification](Titanification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/charm.png) [Charm](Charm-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/body_armor.png) [Body Armor](Body-Armor-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/blood_mist.png) [Blood Mist](Blood-Mist-(Tensura-Reincarnated-abilitie))
- ![](assets/icons/tensura/skill/drain.png) [Drain](Drain-(Tensura-Reincarnated))

## Learnable skills

This race can learn these skills through training.

- ![](assets/icons/tensura/skill/infinite_regeneration.png) [Infinite Regeneration](Infinite-Regeneration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/poison_nullification.png) [Poison Nullification](Poison-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_resistance.png) [Magic Resistance](Magic-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/spatial_motion.png) [Spatial Motion](Spatial-Motion-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/majesty.png) [Majesty](Majesty-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/physical_attack_resistance.png) [Physical Attack Resistance](Physical-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/snake_eye.png) [Snake Eye](Snake-Eye-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/ultraspeed_regeneration.png) [Ultraspeed Regeneration](Ultraspeed-Regeneration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/darkness_attack_nullification.png) [Darkness Attack Nullification](Darkness-Attack-Nullification-(Tensura-Reincarnated))
- ![](assets/icons/ascension/skill/prickly_hands.png) [Prickly Hands](Prickly-Hands-(Ascension))
- ![](assets/icons/ascension/skill/blood_resistance.png) [Blood Resistance](Blood-Resistance-(Ascension))
- ![](assets/icons/ascension/skill/blood_manipulation.png) [Blood Manipulation](Blood-Manipulation-(Ascension))
- ![](assets/icons/tensura/skill/mana_manipulation.png) [Mana Manipulation](Mana-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/mortal_fear.png) [Mortal Fear](Mortal-Fear-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/poison_resistance.png) [Poison Resistance](Poison-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_sense.png) [Magic Sense](Magic-Sense-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/danger_sense.png) [Danger Sense](Danger-Sense-(Tensura-Reincarnated))
- ![](assets/icons/ascension/skill/blood_frenzy.png) [Blood Frenzy](Blood-Frenzy-(Ascension))
- ![](assets/icons/tensura/skill/darkness_attack_resistance.png) [Darkness Attack Resistance](Darkness-Attack-Resistance-(Tensura-Reincarnated))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0.45 | add |
| Scale | 0.35 | add |
| Scale | 0.3 | add |
| Scale | 0.25 | add |
| Scale | 0.2 | add |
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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/progenitor-bloodfiend/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/progenitor-bloodfiend/)</sub>

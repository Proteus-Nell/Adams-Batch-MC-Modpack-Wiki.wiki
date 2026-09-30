# Lich King

<small>[Ascension](Ascension) &rsaquo; [Races](Ascension-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `ascension:lich_king` |
| **Stage** | <span class="stage stage-final">Final</span> |
| **Difficulty** | Extreme |
| **Alignment** | Majin |
| **Aura** | 100 - 500 |
| **Magicule** | 2,000 - 3,000 |
| **Health bonus** | 0 |
| **Spiritual health bonus** | 0 |
| **Attack damage bonus** | 0 |
| **Movement speed bonus** | 0 |

</div>

> Apex of the mage path. Spatial Domination, All-Seeing Eye, Mortal Fear and Majesty.

## Evolution

- **Evolves from:** [Lich](Lich-(Ascension))

### Requirements to evolve into Lich King

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Reach Existence Points of 4,000,000 | 50% |
| True Demon Lord | 50% |

### Evolution tree

```mermaid
flowchart LR
  r0["Cursed Dreadnaught"]
  r1["Cursed Mariner"]
  r2["Dark Lord Dullahan"]
  r3["Davy Jones"]
  r4["Death Knight"]
  r5["Dullahan"]
  r6["Elder Lich"]
  r7["Lich"]
  r8["Lich King"]
  r9["Mage Skeleton"]
  r10["Phantom Corsair"]
  r11["Skeleton Warrior"]
  r12["Skeleton"]
  r13["Zombie"]
  r14["Divine Human"]
  r15["Divine Skeleton"]
  r16["Divine Vampire"]
  r17["Enlightened Human"]
  r18["Ghoul"]
  r19["Human"]
  r20["Human Saint"]
  r21["Spirit Skeleton"]
  r22["Vampire"]
  r23["Vampire Lord"]
  r24["Vampire Overcomer"]
  r25["Wight"]
  r26["Wight King"]
  r0 --> r10
  r1 --> r0
  r4 --> r5
  r5 --> r2
  r6 --> r7
  r7 --> r8
  r9 --> r6
  r10 --> r3
  r11 --> r4
  r12 --> r9
  r12 --> r11
  r13 --> r12
  r15 --> r26
  r16 --> r22
  r17 --> r20
  r18 --> r22
  r18 --> r23
  r19 --> r17
  r19 --> r20
  r19 --> r22
  r20 --> r14
  r21 --> r15
  r21 --> r26
  r22 --> r23
  r22 --> r24
  r23 --> r16
  r23 --> r22
  r24 --> r22
  r24 --> r23
  r25 --> r1
  r25 --> r13
  r25 --> r19
  r25 --> r21
  r25 --> r26
  r26 --> r21
```

## Learnable skills

This race can learn these skills through training.

- ![](assets/icons/tensura/skill/spatial_domination.png) [Spatial Domination](Spatial-Domination-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/mortal_fear.png) [Mortal Fear](Mortal-Fear-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/all_seeing_eye.png) [All-seeing Eye](All-seeing-Eye-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/majesty.png) [Majesty](Majesty-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/spatial_manipulation.png) [Spatial Manipulation](Spatial-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_darkness_transform.png) [Magic Darkness Transform](Magic-Darkness-Transform-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/sage.png) [Sage](Sage-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/create_lesser_undead.png) [Create Lesser Undead](Create-Lesser-Undead-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/create_greater_undead.png) [Create Greater Undead](Create-Greater-Undead-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_resistance.png) [Magic Resistance](Magic-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/flame_manipulation.png) [Flame Manipulation](Flame-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/water_manipulation.png) [Water Manipulation](Water-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/earth_manipulation.png) [Earth Manipulation](Earth-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/wind_manipulation.png) [Wind Manipulation](Wind-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/thought_acceleration.png) [Thought Acceleration](Thought-Acceleration-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_sense.png) [Magic Sense](Magic-Sense-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/poison_resistance.png) [Poison Resistance](Poison-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/pierce_resistance.png) [Pierce Resistance](Pierce-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/paralysis_resistance.png) [Paralysis Resistance](Paralysis-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/pain_resistance.png) [Pain Resistance](Pain-Resistance-(Tensura-Reincarnated))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0 | add |
| Max Health | 0 | add |
| Max Spiritual Health | 0 | add |
| Attack Damage | 0 | add |
| Attack Speed | -0.2 | add |
| Knockback Resistance | 0 | add |
| Movement Speed | 0 | add |
| Swim Speed Multiplier | 0 | add |

## Stats (config defaults)

Set in [`config/tensura/race/wight_config.toml`](Tensura-Reincarnated-config-wight_config).

| Option | Default | Description |
|---|---|---|
| `Wight.minAura` | 100 | Minimal aura. |
| `Wight.maxAura` | 500 | Maximum aura. |
| `Wight.minMagicule` | 2,000 | Minimal magicule. |
| `Wight.maxMagicule` | 3,000 | Maximum magicule. |
| `Wight.size` | 0 | Bonus Size. |
| `Wight.maxHealth` | 0 | Bonus Max Health. |
| `Wight.maxSpiritualHealth` | 0 | Bonus Max Spiritual Health. |
| `Wight.attack` | 0 | Bonus Attack Damage. |
| `Wight.attackSpeed` | -0.2 | Bonus Attack Speed. |
| `Wight.knockbackResistance` | 0 | Bonus Knockback Resistance. |
| `Wight.movementSpeed` | 0 | Bonus Movement Speed. |
| `Wight.swimSpeed` | 0 | Bonus Swimming Speed Multiplier. |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/lich-king/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/ascension/races/lich-king/)</sub>

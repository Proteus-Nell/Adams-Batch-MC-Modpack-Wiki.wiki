# Ninehead

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Races](TR-Nightmares-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `trnightmare:ninehead` |
| **Stage** | <span class="stage stage-in-between">In-between</span> |
| **Difficulty** | Intermediate |
| **Alignment** | Default |
| **Aura** | 70,000 - 130,000 |
| **Magicule** | 140,000 - 260,000 |
| **Health bonus** | 295 |
| **Spiritual health bonus** | 430 |
| **Attack damage bonus** | 1.7 |
| **Movement speed bonus** | 0.045 |
| **EP to evolve into** | 160,000 |

</div>

> A powerful fox evolution approaching legendary status.

## Evolution

- **Evolves from:** [Greater Mystic Fox](Greater-Mystic-Fox-(TR-Nightmares))
- **Evolves into:** [Ninetail](Ninetail-(TR-Nightmares))
- **Default evolution:** [Ninetail](Ninetail-(TR-Nightmares))
- **During the Harvest Festival:** [Ninetail](Ninetail-(TR-Nightmares))

### Requirements to evolve into Ninehead

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Reach Existence Points of 160,000 | 100% |

### Evolution tree

```mermaid
flowchart LR
  r0["Divine Fox"]
  r1["Greater Mystic Fox"]
  r2["Lesser Mystic Fox"]
  r3["Ninehead"]
  r4["Ninetail"]
  r5["Soul Beast"]
  r1 --> r3
  r2 --> r1
  r3 --> r4
  r4 --> r5
  r5 --> r0
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/abnormal_condition_nullification.png) [Abnormal Condition Nullification](Abnormal-Condition-Nullification-(Tensura-Reincarnated))
-  [Beast Unification](Beast-Unification-(TR-Nightmares))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0 | add |
| Max Health | 295 | add |
| Max Spiritual Health | 430 | add |
| Attack Damage | 1.7 | add |
| Attack Speed | 0.25 | add |
| Knockback Resistance | 0.35 | add |
| Movement Speed | 0.045 | add |
| Swim Speed Multiplier | 0.08 | add |

## Stats (config defaults)

Set in [`config/nightmare/race/mystic_fox_config.toml`](TR-Nightmares-config-mystic_fox_config).

| Option | Default | Description |
|---|---|---|
| `Ninehead.epRequirement` | 160,000 |  |
| `Ninehead.minAura` | 70,000 |  |
| `Ninehead.maxAura` | 130,000 |  |
| `Ninehead.minMagicule` | 140,000 |  |
| `Ninehead.maxMagicule` | 260,000 |  |
| `Ninehead.size` | 0 |  |
| `Ninehead.maxHealth` | 295 |  |
| `Ninehead.maxSpiritualHealth` | 430 |  |
| `Ninehead.attack` | 1.7 |  |
| `Ninehead.attackSpeed` | 0.25 |  |
| `Ninehead.knockbackResistance` | 0.35 |  |
| `Ninehead.movementSpeed` | 0.045 |  |
| `Ninehead.swimSpeed` | 0.08 |  |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/ninehead/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/ninehead/)</sub>

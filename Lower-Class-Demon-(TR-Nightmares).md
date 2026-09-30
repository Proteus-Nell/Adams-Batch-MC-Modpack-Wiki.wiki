# Lower-Class Demon

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Races](TR-Nightmares-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `trnightmare:lower_class_demon` |
| **Stage** | <span class="stage stage-starting">Starting</span> |
| **Difficulty** | Intermediate |
| **Alignment** | Majin |
| **Aura** | 2,000 - 6,000 |
| **Magicule** | 4,000 - 9,000 |
| **Health bonus** | 12 |
| **Spiritual health bonus** | 70 |
| **Attack damage bonus** | 0.25 |
| **Movement speed bonus** | 0 |

</div>

> A member of the Demon Clan, a warring race that wants nothing but to purposefully serve the Demon King.

## Evolution

- **Evolves into:** [Middle-Class Demon](Middle-Class-Demon-(TR-Nightmares))
- **Default evolution:** [Middle-Class Demon](Middle-Class-Demon-(TR-Nightmares))
- **On awakening (True Demon Lord / True Hero):** [High-Class Demon](High-Class-Demon-(TR-Nightmares))
- **During the Harvest Festival:** [Middle-Class Demon](Middle-Class-Demon-(TR-Nightmares))

### Evolution tree

```mermaid
flowchart LR
  r0["Demon Knight"]
  r1["Demon Prince"]
  r2["Hell Rizer"]
  r3["High-Class Demon"]
  r4["Knight of Black"]
  r5["Lower-Class Demon"]
  r6["Middle-Class Demon"]
  r7["Royal Demon"]
  r8["Ten Commandment"]
  r0 --> r4
  r3 --> r0
  r3 --> r2
  r3 --> r7
  r3 --> r8
  r5 --> r3
  r5 --> r6
  r6 --> r3
  r7 --> r1
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/darkness_attack_resistance.png) [Darkness Attack Resistance](Darkness-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/flame_attack_resistance.png) [Flame Attack Resistance](Flame-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/flame_manipulation.png) [Flame Manipulation](Flame-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_sense.png) [Magic Sense](Magic-Sense-(Tensura-Reincarnated))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0.1 | add |
| Max Health | 12 | add |
| Max Spiritual Health | 70 | add |
| Attack Damage | 0.25 | add |
| Attack Speed | -0.2 | add |
| Knockback Resistance | 0.05 | add |
| Movement Speed | 0 | add |
| Swim Speed Multiplier | 0 | add |

## Stats (config defaults)

Set in [`config/nightmare/race/demon_clan_config.toml`](TR-Nightmares-config-demon_clan_config).

| Option | Default | Description |
|---|---|---|
| `LowerClassDemon.minAura` | 2,000 | Minimal aura. |
| `LowerClassDemon.maxAura` | 6,000 | Maximum aura. |
| `LowerClassDemon.minMagicule` | 4,000 | Minimal magicule. |
| `LowerClassDemon.maxMagicule` | 9,000 | Maximum magicule. |
| `LowerClassDemon.size` | 0.1 | Bonus Size. |
| `LowerClassDemon.maxHealth` | 12 | Bonus Max Health. |
| `LowerClassDemon.maxSpiritualHealth` | 70 | Bonus Max Spiritual Health. |
| `LowerClassDemon.attack` | 0.25 | Bonus Attack Damage. |
| `LowerClassDemon.attackSpeed` | -0.2 | Bonus Attack Speed. |
| `LowerClassDemon.knockbackResistance` | 0.05 | Bonus Knockback Resistance. |
| `LowerClassDemon.movementSpeed` | 0 | Bonus Movement Speed. |
| `LowerClassDemon.swimSpeed` | 0 | Bonus Swimming Speed Multiplier. |
| `LowerClassDemon.intrinsicPool` | "tensura:self_regeneration", "tensura:magic_sense", "tensura:flame_manipulation" | List of intrinsic skills Lower Class Demon can randomly receive. |
| `LowerClassDemon.intrinsicCount` | 0 | How many intrinsic skills are rolled from the pool (if used). |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/lower-class-demon/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/lower-class-demon/)</sub>

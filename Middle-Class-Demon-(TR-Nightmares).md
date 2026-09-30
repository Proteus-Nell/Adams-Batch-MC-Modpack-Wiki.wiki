# Middle-Class Demon

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Races](TR-Nightmares-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `trnightmare:mid_class_demon` |
| **Stage** | <span class="stage stage-in-between">In-between</span> |
| **Difficulty** | Intermediate |
| **Alignment** | Majin |
| **Aura** | 6,000 - 14,000 |
| **Magicule** | 10,000 - 22,000 |
| **Health bonus** | 28 |
| **Spiritual health bonus** | 130 |
| **Attack damage bonus** | 0.45 |
| **Movement speed bonus** | 0 |
| **EP to evolve into** | 45,000 |

</div>

## Evolution

- **Evolves from:** [Lower-Class Demon](Lower-Class-Demon-(TR-Nightmares))
- **Evolves into:** [High-Class Demon](High-Class-Demon-(TR-Nightmares))
- **Default evolution:** [High-Class Demon](High-Class-Demon-(TR-Nightmares))
- **On awakening (True Demon Lord / True Hero):** [High-Class Demon](High-Class-Demon-(TR-Nightmares))
- **During the Harvest Festival:** [High-Class Demon](High-Class-Demon-(TR-Nightmares))

### Requirements to evolve into Middle-Class Demon

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Reach Existence Points of 45,000 | 50% |
| Consume 10 of [Soul Essence](Soul-Essence-(TR-Nightmares)) | 50% |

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

- ![](assets/icons/tensura/skill/physical_attack_resistance.png) [Physical Attack Resistance](Physical-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/ultraspeed_regeneration.png) [Ultraspeed Regeneration](Ultraspeed-Regeneration-(Tensura-Reincarnated))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0.08 | add |
| Max Health | 28 | add |
| Max Spiritual Health | 130 | add |
| Attack Damage | 0.45 | add |
| Attack Speed | -0.1 | add |
| Knockback Resistance | 0.1 | add |
| Movement Speed | 0 | add |
| Swim Speed Multiplier | 0 | add |

## Stats (config defaults)

Set in [`config/nightmare/race/demon_clan_config.toml`](TR-Nightmares-config-demon_clan_config).

| Option | Default | Description |
|---|---|---|
| `MidClassDemon.epRequirement` | 45,000 | EP required to evolve from Lower Class Demon into Mid Class Demon (EvolutionRequirement.EPRequirement). |
| `MidClassDemon.essenceRequirement` | 10 | Soul Essence required to evolve from Lower Class Demon into Mid Class Demon (EvolutionRequirement.ItemConsumeRequirement). |
| `MidClassDemon.minAura` | 6,000 | Minimal aura. |
| `MidClassDemon.maxAura` | 14,000 | Maximum aura. |
| `MidClassDemon.minMagicule` | 10,000 | Minimal magicule. |
| `MidClassDemon.maxMagicule` | 22,000 | Maximum magicule. |
| `MidClassDemon.size` | 0.08 | Bonus Size. |
| `MidClassDemon.maxHealth` | 28 | Bonus Max Health. |
| `MidClassDemon.maxSpiritualHealth` | 130 | Bonus Max Spiritual Health. |
| `MidClassDemon.attack` | 0.45 | Bonus Attack Damage. |
| `MidClassDemon.attackSpeed` | -0.1 | Bonus Attack Speed. |
| `MidClassDemon.knockbackResistance` | 0.1 | Bonus Knockback Resistance. |
| `MidClassDemon.movementSpeed` | 0 | Bonus Movement Speed. |
| `MidClassDemon.swimSpeed` | 0 | Bonus Swimming Speed Multiplier. |
| `MidClassDemon.intrinsicPool` | "tensura:ultraspeed_regeneration" | Intrinsic pool (if used). |
| `MidClassDemon.intrinsicCount` | 0 | Intrinsic count (if used). |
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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/mid-class-demon/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/mid-class-demon/)</sub>

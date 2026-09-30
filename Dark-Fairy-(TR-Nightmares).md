# Dark Fairy

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Races](TR-Nightmares-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `trnightmare:dark_fairy` |
| **Stage** | <span class="stage stage-in-between">In-between</span> |
| **Difficulty** | Hard |
| **Alignment** | Majin |
| **Aura** | 24,000 - 48,000 |
| **Magicule** | 40,000 - 80,000 |
| **Health bonus** | 230 |
| **Spiritual health bonus** | 690 |
| **Attack damage bonus** | 5 |
| **Movement speed bonus** | 0.11 |
| **EP to evolve into** | 80,000 |

</div>

## Evolution

- **Evolves from:** [qHigher Fairy](qHigher-Fairy-(TR-Nightmares))
- **Evolves into:** [Slayer Fairy](Slayer-Fairy-(TR-Nightmares))
- **Default evolution:** [Slayer Fairy](Slayer-Fairy-(TR-Nightmares))
- **On awakening (True Demon Lord / True Hero):** [Slayer Fairy](Slayer-Fairy-(TR-Nightmares))
- **During the Harvest Festival:** [Slayer Fairy](Slayer-Fairy-(TR-Nightmares))

### Requirements to evolve into Dark Fairy

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Reach Existence Points of 80,000 | 34% |
| Consume 10 of [Life Essence](Life-Essence-(TR-Nightmares)) | 33% |
| Consume 20 of [Daemon Essence](Daemon-Essence-(Tensura-Reincarnated)) | 33% |

### Evolution tree

```mermaid
flowchart LR
  r0["Dark Fairy"]
  r1["Fairy Druid"]
  r2["qFairy pPrince"]
  r3["Fairy Princess"]
  r4["Guardian Of qThe Tree"]
  r5["qHigher Fairy"]
  r6["Lesser Fairy"]
  r7["Lost Fairy"]
  r8["Sacred qTree sChild"]
  r9["Slayer Fairy"]
  r10["pTrue qFairy pKing"]
  r0 --> r9
  r1 --> r3
  r2 --> r8
  r3 --> r4
  r5 --> r0
  r5 --> r1
  r5 --> r2
  r6 --> r5
  r8 --> r10
  r9 --> r7
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/darkness_attack_resistance.png) [Darkness Attack Resistance](Darkness-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/abnormal_condition_resistance.png) [Abnormal Condition Resistance](Abnormal-Condition-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_darkness_transform.png) [Magic Darkness Transform](Magic-Darkness-Transform-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/violent_break.png) [Violent Break](Violent-Break-(Tensura-Reincarnated))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | -0.5 | add |
| Max Health | 230 | add |
| Max Spiritual Health | 690 | add |
| Attack Damage | 5 | add |
| Attack Speed | 3 | add |
| Knockback Resistance | 0.6 | add |
| Movement Speed | 0.11 | add |
| Swim Speed Multiplier | 0.11 | add |

## Stats (config defaults)

Set in [`config/nightmare/race/fairy_clan_config.toml`](TR-Nightmares-config-fairy_clan_config).

| Option | Default | Description |
|---|---|---|
| `DarkFairy.epRequirement` | 80,000 | Existence points required to evolve into Dark Fairy. |
| `DarkFairy.essenceRequirementLife` | 10 | Life Essence required to evolve into Dark Fairy. |
| `DarkFairy.essenceRequirementDaemon` | 20 | Daemon Essence required to evolve into Dark Fairy. |
| `DarkFairy.minAura` | 24,000 | Minimal aura. |
| `DarkFairy.maxAura` | 48,000 | Maximum aura. |
| `DarkFairy.minMagicule` | 40,000 | Minimal magicule. |
| `DarkFairy.maxMagicule` | 80,000 | Maximum magicule. |
| `DarkFairy.size` | -0.5 | Bonus Size. |
| `DarkFairy.maxHealth` | 230 | Bonus Max Health. |
| `DarkFairy.maxSpiritualHealth` | 690 | Bonus Max Spiritual Health. |
| `DarkFairy.attack` | 5 | Bonus Attack Damage. |
| `DarkFairy.attackSpeed` | 3 | Bonus Attack Speed. |
| `DarkFairy.knockbackResistance` | 0.6 | Bonus Knockback Resistance. |
| `DarkFairy.movementSpeed` | 0.11 | Bonus Movement Speed. |
| `DarkFairy.swimSpeed` | 0.11 | Bonus Swimming Speed Multiplier. |
| `HigherFairy.epRequirement` | 40,000 | Existence points required to evolve into Higher Fairy. |
| `HigherFairy.essenceRequirementLife` | 10 | Number of life essence required to evolve into Higher Fairy. |
| `HigherFairy.minAura` | 25,000 | Minimal aura. |
| `HigherFairy.maxAura` | 50,000 | Maximum aura. |
| `HigherFairy.minMagicule` | 15,000 | Minimal magicule. |
| `HigherFairy.maxMagicule` | 30,000 | Maximum magicule. |
| `HigherFairy.size` | -0.5 | Bonus Size. |
| `HigherFairy.maxHealth` | 10 | Bonus Max Health. |
| `HigherFairy.maxSpiritualHealth` | 150 | Bonus Max Spiritual Health. |
| `HigherFairy.attack` | 0 | Bonus Attack Damage. |
| `HigherFairy.attackSpeed` | 1 | Bonus Attack Speed. |
| `HigherFairy.knockbackResistance` | 0 | Bonus Knockback Resistance. |
| `HigherFairy.movementSpeed` | 0.04 | Bonus Movement Speed. |
| `HigherFairy.swimSpeed` | 0.04 | Bonus Swimming Speed Multiplier. |
| `LesserFairy.minAura` | 500 | Minimal aura. |
| `LesserFairy.maxAura` | 500 | Maximum aura. |
| `LesserFairy.minMagicule` | 1,500 | Minimal magicule. |
| `LesserFairy.maxMagicule` | 5,500 | Maximum magicule. |
| `LesserFairy.size` | -1 | Bonus Size. |
| `LesserFairy.maxHealth` | -10 | Bonus Max Health. |
| `LesserFairy.maxSpiritualHealth` | 90 | Bonus Max Spiritual Health. |
| `LesserFairy.attack` | 0 | Bonus Attack Damage. |
| `LesserFairy.attackSpeed` | -0.2 | Bonus Attack Speed. |
| `LesserFairy.knockbackResistance` | 0 | Bonus Knockback Resistance. |
| `LesserFairy.movementSpeed` | 0.02 | Bonus Movement Speed. |
| `LesserFairy.swimSpeed` | 0.02 | Bonus Swimming Speed Multiplier. |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/dark-fairy/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/dark-fairy/)</sub>

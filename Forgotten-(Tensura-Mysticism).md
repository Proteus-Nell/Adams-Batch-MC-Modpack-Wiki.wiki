# Forgotten

<small>[Tensura: Mysticism](Tensura-Mysticism) &rsaquo; [Races](Tensura-Mysticism-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `mysticism:forgotten` |
| **Stage** | <span class="stage stage-starting">Starting</span> |
| **Difficulty** | Intermediate |
| **Alignment** | Majin |
| **Aura** | 100 - 600 |
| **Magicule** | 425 - 700 |
| **Health bonus** | 0 |
| **Spiritual health bonus** | 0 |
| **Attack damage bonus** | -1 |
| **Movement speed bonus** | 0 |

</div>

> The Forgotten Race struggle to remember. A ghost, an apparition of something that used to be. The remains of a soul from someone long departed, that couldn’t be reused in reincarnation. Left behind to linger the world eternally.

## Evolution

- **Evolves into:** [Remnant](Remnant-(Tensura-Mysticism))
- **Default evolution:** [Remnant](Remnant-(Tensura-Mysticism))
- **On awakening (True Demon Lord / True Hero):** [Revenant](Revenant-(Tensura-Mysticism))
- **During the Harvest Festival:** [Remnant](Remnant-(Tensura-Mysticism))

### Evolution tree

```mermaid
flowchart LR
  r0["Ascended"]
  r1["Divine Excelsius"]
  r2["Divine Inferius"]
  r3["Empty"]
  r4["Forgotten"]
  r5["Remnant"]
  r6["Revenant"]
  r7["Whole"]
  r0 --> r1
  r3 --> r6
  r4 --> r5
  r4 --> r6
  r5 --> r3
  r5 --> r6
  r5 --> r7
  r6 --> r2
  r7 --> r0
```

## Traits

- Spawns as a spiritual lifeform
- Spiritual lifeform

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0 | add |
| Max Health | 0 | add |
| Max Spiritual Health | 0 | add |
| Attack Damage | -1 | add |
| Attack Speed | 0 | add |
| Knockback Resistance | 1 | add |
| Movement Speed | 0 | add |
| Swim Speed Multiplier | 0 | add |

## Stats (config defaults)

Set in [`config/mysticism/race/forgotten_config.toml`](Tensura-Mysticism-config-forgotten_config).

| Option | Default | Description |
|---|---|---|
| `Forgotten.minAura` | 100 | Minimal aura. |
| `Forgotten.maxAura` | 600 | Maximum aura. |
| `Forgotten.minMagicule` | 425 | Minimal magicule. |
| `Forgotten.maxMagicule` | 700 | Maximum magicule. |
| `Forgotten.size` | 0 | Bonus Size. |
| `Forgotten.maxHealth` | 0 | Bonus Max Health. |
| `Forgotten.maxSpiritualHealth` | 0 | Bonus Max Spiritual Health. |
| `Forgotten.attack` | -1 | Bonus Attack Damage. |
| `Forgotten.attackSpeed` | 0 | Bonus Attack Speed. |
| `Forgotten.knockbackResistance` | 1 | Bonus Knockback Resistance. |
| `Forgotten.movementSpeed` | 0 | Bonus Movement Speed. |
| `Forgotten.swimSpeed` | 0 | Bonus Swimming Speed Multiplier. |
| `Forgotten.intrinsicSkills` | "tensura:spiritual_attack_resistance", "tensura:possession", "mysticism:relapse" | The list of intrinsic skills that the race gets. |

## Tags

`tensura:races/spawn_as_spiritual`, `tensura:races/spiritual`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-mysticism/races/forgotten/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-mysticism/races/forgotten/)</sub>

# Fallen Lesser Angel

<small>[Tensura: Mysticism](Tensura-Mysticism) &rsaquo; [Races](Tensura-Mysticism-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `mysticism:fallen_lesser_angel` |
| **Stage** | <span class="stage stage-starting">Starting</span> |
| **Difficulty** | Easy |
| **Alignment** | Majin |
| **Aura** | 4,500 - 5,500 |
| **Magicule** | 5,500 - 7,500 |
| **Health bonus** | 20 |
| **Spiritual health bonus** | 90 |
| **Attack damage bonus** | 0.4 |
| **Movement speed bonus** | 0.01 |

</div>

> A lesser angel that got corrupted by magicules, despite that, they still retain the light element.

## Evolution

- **Evolves into:** [Fallen Greater Angel](Fallen-Greater-Angel-(Tensura-Mysticism))
- **Default evolution:** [Fallen Greater Angel](Fallen-Greater-Angel-(Tensura-Mysticism))
- **On awakening (True Demon Lord / True Hero):** [Fallen SoulAberration](Fallen-SoulAberration-(Tensura-Mysticism))
- **During the Harvest Festival:** [Fallen Greater Angel](Fallen-Greater-Angel-(Tensura-Mysticism))

### Evolution tree

```mermaid
flowchart LR
  r0["Fallen Arch Angel"]
  r1["Fallen SoulAberration"]
  r2["Fallen Greater Angel"]
  r3["Fallen Lesser Angel"]
  r4["Fallen ReaperAberration"]
  r0 --> r1
  r1 --> r4
  r2 --> r0
  r2 --> r1
  r3 --> r1
  r3 --> r2
```

## Traits

- Has creative-style flight
- Spiritual lifeform

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0 | add |
| Max Health | 20 | add |
| Max Spiritual Health | 90 | add |
| Attack Damage | 0.4 | add |
| Attack Speed | 0 | add |
| Knockback Resistance | 0.1 | add |
| Movement Speed | 0.01 | add |
| Swim Speed Multiplier | 0 | add |

## Stats (config defaults)

Set in [`config/mysticism/race/angel_config.toml`](Tensura-Mysticism-config-angel_config).

| Option | Default | Description |
|---|---|---|
| `FallenLesserAngel.essenceRequired` | 1 | Quantity of demon essence required to become a fallen lesser angel as a lesser angel. |
| `FallenLesserAngel.minAura` | 4,500 | Minimal aura. |
| `FallenLesserAngel.maxAura` | 5,500 | Maximum aura. |
| `FallenLesserAngel.minMagicule` | 5,500 | Minimal magicule. |
| `FallenLesserAngel.maxMagicule` | 7,500 | Maximum magicule. |
| `FallenLesserAngel.size` | 0 | Bonus Size. |
| `FallenLesserAngel.maxHealth` | 20 | Bonus Max Health. |
| `FallenLesserAngel.maxSpiritualHealth` | 90 | Bonus Max Spiritual Health. |
| `FallenLesserAngel.attack` | 0.4 | Bonus Attack Damage. |
| `FallenLesserAngel.attackSpeed` | 0 | Bonus Attack Speed. |
| `FallenLesserAngel.knockbackResistance` | 0.1 | Bonus Knockback Resistance. |
| `FallenLesserAngel.movementSpeed` | 0.01 | Bonus Movement Speed. |
| `FallenLesserAngel.swimSpeed` | 0 | Bonus Swimming Speed Multiplier. |
| `FallenLesserAngel.intrinsicSkills` | "tensura:magic_resistance", "mysticism:light_manipulation" | The list of intrinsic skills that the race gets. |

## Tags

`tensura:races/has_creative_flight`, `tensura:races/spiritual`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-mysticism/races/fallen-lesser-angel/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-mysticism/races/fallen-lesser-angel/)</sub>

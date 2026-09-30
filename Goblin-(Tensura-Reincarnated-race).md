# Goblin

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Races](Tensura-Reincarnated-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `tensura:goblin` |
| **Stage** | <span class="stage stage-starting">Starting</span> |
| **Difficulty** | Hard |
| **Alignment** | Default |
| **Aura** | 300 - 300 |
| **Magicule** | 700 - 700 |
| **Health bonus** | -8 |
| **Spiritual health bonus** | -16 |
| **Attack damage bonus** | -0.5 |
| **Movement speed bonus** | -0.02 |

</div>

> A race of Sprite Demi-Humans. They seem to be descended from the offspring of Dwarves and Oni.

## Evolution

- **Evolves into:** [Hobgoblin](Hobgoblin-(Tensura-Reincarnated))
- **Default evolution:** [Hobgoblin](Hobgoblin-(Tensura-Reincarnated))
- **On awakening (True Demon Lord / True Hero):** [Hobgoblin Saint](Hobgoblin-Saint-(Tensura-Reincarnated))
- **During the Harvest Festival:** [Hobgoblin](Hobgoblin-(Tensura-Reincarnated))

### Evolution tree

```mermaid
flowchart LR
  r0["Death Oni"]
  r1["Divine Fighter"]
  r2["Divine Oni"]
  r3["Enlightened Hobgoblin"]
  r4["Enlightened Ogre"]
  r5["Goblin"]
  r6["Hobgoblin"]
  r7["Hobgoblin Saint"]
  r8["Kijin"]
  r9["Mystic Oni"]
  r10["Ogre"]
  r11["Spirit Oni"]
  r12["Wicked Oni"]
  r0 --> r1
  r0 --> r2
  r3 --> r7
  r4 --> r9
  r4 --> r11
  r4 --> r12
  r5 --> r6
  r5 --> r7
  r6 --> r3
  r6 --> r7
  r6 --> r10
  r7 --> r2
  r8 --> r9
  r8 --> r11
  r8 --> r12
  r9 --> r11
  r10 --> r4
  r10 --> r8
  r10 --> r11
  r11 --> r2
  r12 --> r0
  r12 --> r11
```

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | -0.25 | add |
| Max Health | -8 | add |
| Max Spiritual Health | -16 | add |
| Attack Damage | -0.5 | add |
| Attack Speed | -0.5 | add |
| Knockback Resistance | 0 | add |
| Movement Speed | -0.02 | add |
| Swim Speed Multiplier | -0.2 | add |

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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/races/goblin/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/races/goblin/)</sub>

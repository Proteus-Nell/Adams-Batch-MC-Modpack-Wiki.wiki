# Lesser Giant

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Races](TR-Nightmares-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `trnightmare:lesser_giant` |
| **Stage** | <span class="stage stage-starting">Starting</span> |
| **Difficulty** | Hard |
| **Alignment** | Default |
| **Aura** | 500 - 500 |
| **Magicule** | 1,500 - 5,500 |
| **Health bonus** | 80 |
| **Spiritual health bonus** | 240 |
| **Attack damage bonus** | 2 |
| **Movement speed bonus** | 0.04 |

</div>

> The Giants are identical to humans with the exception that they are much larger in size. Their way of dress is similar to that of a Savage Tribe.

## Evolution

- **Evolves into:** [Giant Dancer](Giant-Dancer-(TR-Nightmares)), [Giant Warrior](Giant-Warrior-(TR-Nightmares))
- **Default evolution:** [Giant Warrior](Giant-Warrior-(TR-Nightmares))
- **On awakening (True Demon Lord / True Hero):** [Giant Warrior](Giant-Warrior-(TR-Nightmares))
- **During the Harvest Festival:** [Giant Warrior](Giant-Warrior-(TR-Nightmares))

### Evolution tree

```mermaid
flowchart LR
  r0["Big Cutie"]
  r1["Earthshaker pDancer"]
  r2["Fang of Earth"]
  r3["Giant Dancer"]
  r4["Giant Elder"]
  r5["Giant King"]
  r6["Giant Queen"]
  r7["Giant Warrior"]
  r8["God Of Earth"]
  r9["Lesser Giant"]
  r10["Mutant Giant"]
  r11["One Eyed God"]
  r0 --> r1
  r1 --> r6
  r2 --> r5
  r3 --> r0
  r3 --> r4
  r4 --> r2
  r7 --> r4
  r7 --> r10
  r9 --> r3
  r9 --> r7
  r10 --> r11
  r11 --> r8
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/earth_attack_resistance.png) [Earth Attack Resistance](Earth-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/physical_attack_resistance.png) [Physical Attack Resistance](Physical-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/earth_manipulation.png) [Earth Manipulation](Earth-Manipulation-(Tensura-Reincarnated))
- ![](assets/icons/trnightmare/skill/heavy_metal.png) [Heavy METAL!](Heavy-METAL-(TR-Nightmares))
-  [Size Condense](Size-Condense-(TR-Nightmares))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0.5 | add |
| Max Health | 80 | add |
| Max Spiritual Health | 240 | add |
| Attack Damage | 2 | add |
| Attack Speed | 0 | add |
| Knockback Resistance | 0.5 | add |
| Movement Speed | 0.04 | add |
| Swim Speed Multiplier | 0.04 | add |

## Stats (config defaults)

Set in [`config/nightmare/race/giant_clan_config.toml`](TR-Nightmares-config-giant_clan_config).

| Option | Default | Description |
|---|---|---|
| `LesserGiant.minAura` | 500 | Minimal aura. |
| `LesserGiant.maxAura` | 500 | Maximum aura. |
| `LesserGiant.minMagicule` | 1,500 | Minimal magicule. |
| `LesserGiant.maxMagicule` | 5,500 | Maximum magicule. |
| `LesserGiant.size` | 0.5 | Bonus Size. |
| `LesserGiant.maxHealth` | 80 | Bonus Max Health. |
| `LesserGiant.maxSpiritualHealth` | 240 | Bonus Max Spiritual Health. |
| `LesserGiant.attack` | 2 | Bonus Attack Damage. |
| `LesserGiant.attackSpeed` | 0 | Bonus Attack Speed. |
| `LesserGiant.knockbackResistance` | 0.5 | Bonus Knockback Resistance. |
| `LesserGiant.movementSpeed` | 0.04 | Bonus Movement Speed. |
| `LesserGiant.swimSpeed` | 0.04 | Bonus Swimming Speed Multiplier. |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/lesser-giant/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/lesser-giant/)</sub>

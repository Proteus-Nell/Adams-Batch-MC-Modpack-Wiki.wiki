# Lesser hGoddess

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Races](TR-Nightmares-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `trnightmare:lesser_goddess` |
| **Stage** | <span class="stage stage-starting">Starting</span> |
| **Difficulty** | Easy |
| **Alignment** | Holy |
| **Aura** | 2,000 - 4,000 |
| **Magicule** | 500 - 1,000 |
| **Health bonus** | 25 |
| **Spiritual health bonus** | 90 |
| **Attack damage bonus** | 0.7 |
| **Movement speed bonus** | 0.02 |

</div>

> The Goddess Clan are the Children of the Supreme Being and are qworshipped and ipraised by the other races, or, feared and hated by them. The Goddess Clan are seen as the ultimate beings of spurity and creatures of virtue,

## Evolution

- **Evolves into:** [Medium hGoddess](Medium-hGoddess-(TR-Nightmares))
- **Default evolution:** [Medium hGoddess](Medium-hGoddess-(TR-Nightmares))
- **On awakening (True Demon Lord / True Hero):** [Medium hGoddess](Medium-hGoddess-(TR-Nightmares))
- **During the Harvest Festival:** [Medium hGoddess](Medium-hGoddess-(TR-Nightmares))

### Evolution tree

```mermaid
flowchart LR
  r0["sAccursed gGoddess"]
  r1["Archangqel"]
  r2["Brother Of Chaos"]
  r3["Daughter pOf Light"]
  r4["Divine hSoldier"]
  r5["Higher hGoddess"]
  r6["Lance hCorporal"]
  r7["Lesser hGoddess"]
  r8["Medium hGoddess"]
  r9["Nameless Goddess"]
  r10["Goddess Princess"]
  r11["Wingless Goddess"]
  r3 --> r0
  r4 --> r6
  r5 --> r4
  r5 --> r10
  r5 --> r11
  r6 --> r1
  r7 --> r8
  r8 --> r5
  r9 --> r2
  r10 --> r3
  r11 --> r9
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/holy_attack_resistance.png) [Holy Attack Resistance](Holy-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/light_attack_resistance.png) [Light Attack Resistance](Light-Attack-Resistance-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/magic_light_transform.png) [Magic Light Transform](Magic-Light-Transform-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/heavenly_eye.png) [Heavenly Eye](Heavenly-Eye-(Tensura-Reincarnated))
-  [Goddess hIncarnation](Goddess-hIncarnation-(TR-Nightmares))

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0 | add |
| Max Health | 25 | add |
| Max Spiritual Health | 90 | add |
| Attack Damage | 0.7 | add |
| Attack Speed | -0.2 | add |
| Knockback Resistance | 0.5 | add |
| Movement Speed | 0.02 | add |
| Swim Speed Multiplier | 0.02 | add |

## Stats (config defaults)

Set in [`config/nightmare/race/goddess_clan_config.toml`](TR-Nightmares-config-goddess_clan_config).

| Option | Default | Description |
|---|---|---|
| `LowerClassGoddess.minAura` | 2,000 | Minimal aura. |
| `LowerClassGoddess.maxAura` | 4,000 | Maximum aura. |
| `LowerClassGoddess.minMagicule` | 500 | Minimal magicule. |
| `LowerClassGoddess.maxMagicule` | 1,000 | Maximum magicule. |
| `LowerClassGoddess.size` | 0 | Bonus Size. |
| `LowerClassGoddess.maxHealth` | 25 | Bonus Max Health. |
| `LowerClassGoddess.maxSpiritualHealth` | 90 | Bonus Max Spiritual Health. |
| `LowerClassGoddess.attack` | 0.7 | Bonus Attack Damage. |
| `LowerClassGoddess.attackSpeed` | -0.2 | Bonus Attack Speed. |
| `LowerClassGoddess.knockbackResistance` | 0.5 | Bonus Knockback Resistance. |
| `LowerClassGoddess.movementSpeed` | 0.02 | Bonus Movement Speed. |
| `LowerClassGoddess.swimSpeed` | 0.02 | Bonus Swimming Speed Multiplier. |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/lesser-goddess/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/lesser-goddess/)</sub>

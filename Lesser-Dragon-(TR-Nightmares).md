# Lesser Dragon

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Races](TR-Nightmares-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `trnightmare:lesser_dragon` |
| **Stage** | <span class="stage stage-starting">Starting</span> |
| **Difficulty** | Intermediate |
| **Alignment** | Default |
| **Aura** | 5,000 - 14,000 |
| **Magicule** | 12,000 - 32,000 |
| **Health bonus** | 45 |
| **Spiritual health bonus** | 130 |
| **Attack damage bonus** | 1.8 |
| **Movement speed bonus** | 0.01 |
| **EP to evolve into** | 0 |

</div>

> A young dragon with fierce instincts and rising magical potential.

## Evolution

- **Evolves into:** [Lesser Holy Dragon](Lesser-Holy-Dragon-(TR-Nightmares)), [Lesser Daemonic Dragon](Lesser-Daemonic-Dragon-(TR-Nightmares)), [Lesser Ender Dragon](Lesser-Ender-Dragon-(TR-Nightmares)), [Lesser Nether Dragon](Lesser-Nether-Dragon-(TR-Nightmares)), [Lesser Zombie Dragon](Lesser-Zombie-Dragon-(TR-Nightmares)), [Medium Dragon](Medium-Dragon-(TR-Nightmares)), [Lesser Thrall Dragon](Lesser-Thrall-Dragon-(TR-Nightmares))
- **Default evolution:** [Lesser Zombie Dragon](Lesser-Zombie-Dragon-(TR-Nightmares)), [Medium Dragon](Medium-Dragon-(TR-Nightmares))
- **On awakening (True Demon Lord / True Hero):** [Lesser Zombie Dragon](Lesser-Zombie-Dragon-(TR-Nightmares)), [Medium Dragon](Medium-Dragon-(TR-Nightmares))
- **During the Harvest Festival:** [Lesser Zombie Dragon](Lesser-Zombie-Dragon-(TR-Nightmares)), [Medium Dragon](Medium-Dragon-(TR-Nightmares))

### Evolution tree

```mermaid
flowchart LR
  r0["Arch Daemonic Dragon"]
  r1["Arch Dragon"]
  r2["Daemonic Dragon Lord"]
  r3["Death Dragon"]
  r4["Devil Dragon Lord"]
  r5["Divine Dragon Lord"]
  r6["Divine Gehenna Dragon"]
  r7["Divine Heavenly Dragon"]
  r8["Divine Netherite Dragon"]
  r9["Divine Vampiric Dragon Lord"]
  r10["Divine Void Dragon"]
  r11["Dragon Lord"]
  r12["Element Dragon"]
  r13["Ender Dragon Prince"]
  r14["Gehenna Dragon"]
  r15["Greater Thrall Dragon"]
  r16["Heavenly Dragon"]
  r17["Lesser Daemonic Dragon"]
  r18["Lesser Dragon"]
  r19["Lesser Ender Dragon"]
  r20["Lesser Holy Dragon"]
  r21["Lesser Nether Dragon"]
  r22["Lesser Thrall Dragon"]
  r23["Lesser Zombie Dragon"]
  r24["Medium Daemonic Dragon"]
  r25["Medium Dragon"]
  r26["Medium Ender Dragon"]
  r27["Medium Holy Dragon"]
  r28["Medium Nether Dragon"]
  r29["Medium Zombie Dragon"]
  r30["Netherite Dragon"]
  r31["Saint Dragon"]
  r32["Scrap Dragon"]
  r33["Vampiric Dragon"]
  r34["Vampiric Dragon Lord"]
  r35["Void Dragon"]
  r0 --> r2
  r1 --> r3
  r1 --> r11
  r1 --> r12
  r2 --> r4
  r3 --> r14
  r5 --> r6
  r11 --> r5
  r11 --> r14
  r12 --> r3
  r12 --> r11
  r13 --> r35
  r14 --> r6
  r15 --> r33
  r16 --> r7
  r17 --> r24
  r18 --> r17
  r18 --> r19
  r18 --> r20
  r18 --> r21
  r18 --> r22
  r18 --> r23
  r18 --> r25
  r19 --> r26
  r20 --> r27
  r21 --> r28
  r22 --> r15
  r23 --> r29
  r24 --> r0
  r25 --> r1
  r25 --> r29
  r26 --> r13
  r27 --> r31
  r28 --> r32
  r29 --> r3
  r30 --> r8
  r31 --> r16
  r32 --> r30
  r33 --> r34
  r34 --> r9
  r35 --> r10
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/dragon_ear.png) [Dragon Ear](Dragon-Ear-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/dragon_eye.png) [Dragon Eye](Dragon-Eye-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/dragon_skin.png) [Dragon Skin](Dragon-Skin-(Tensura-Reincarnated))
-  [Size Condense](Size-Condense-(TR-Nightmares))

## Traits

- Has creative-style flight

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0.2 | add |
| Max Health | 45 | add |
| Max Spiritual Health | 130 | add |
| Attack Damage | 1.8 | add |
| Attack Speed | 0.1 | add |
| Knockback Resistance | 0.15 | add |
| Movement Speed | 0.01 | add |
| Swim Speed Multiplier | 0.05 | add |

## Stats (config defaults)

Set in [`config/nightmare/race/dragon_config.toml`](TR-Nightmares-config-dragon_config).

| Option | Default | Description |
|---|---|---|
| `LesserDragon.epRequirement` | 0 | EP requirement to evolve into this tier. |
| `LesserDragon.minAura` | 5,000 |  |
| `LesserDragon.maxAura` | 14,000 |  |
| `LesserDragon.minMagicule` | 12,000 |  |
| `LesserDragon.maxMagicule` | 32,000 |  |
| `LesserDragon.size` | 0.2 |  |
| `LesserDragon.maxHealth` | 45 |  |
| `LesserDragon.maxSpiritualHealth` | 130 |  |
| `LesserDragon.attack` | 1.8 |  |
| `LesserDragon.attackSpeed` | 0.1 |  |
| `LesserDragon.knockbackResistance` | 0.15 |  |
| `LesserDragon.movementSpeed` | 0.01 |  |
| `LesserDragon.swimSpeed` | 0.05 |  |

## Tags

`tensura:races/has_creative_flight`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/lesser-dragon/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/races/lesser-dragon/)</sub>

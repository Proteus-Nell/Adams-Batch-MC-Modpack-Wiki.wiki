# Vampire

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Races](Tensura-Reincarnated-Races)</small>

<div class="infobox">

| | |
|---|---|
| **ID** | `tensura:vampire` |
| **Stage** | <span class="stage stage-in-between">In-between</span> |
| **Difficulty** | Easy |
| **Alignment** | Majin |
| **Aura** | 3,000 - 5,000 |
| **Magicule** | 5,000 - 7,000 |
| **Health bonus** | 10 |
| **Spiritual health bonus** | 0 |
| **Attack damage bonus** | 3 |
| **Movement speed bonus** | 0 |

</div>

> A race of Majin with nearly eternal life. Although they can reproduce, they normally abstain. Hosting overwhelming magical energy and vitality, their flesh never decays.

## Evolution

- **Evolves from:** [Ghoul](Ghoul-(Tensura-Reincarnated)), [Human](Human-(Tensura-Reincarnated)), [Vampire Overcomer](Vampire-Overcomer-(Tensura-Reincarnated)), [Vampire Lord](Vampire-Lord-(Tensura-Reincarnated)), [Divine Vampire](Divine-Vampire-(Tensura-Reincarnated))
- **Evolves into:** [Vampire Overcomer](Vampire-Overcomer-(Tensura-Reincarnated))
- **Default evolution:** [Vampire Overcomer](Vampire-Overcomer-(Tensura-Reincarnated))
- **On awakening (True Demon Lord / True Hero):** [Vampire Lord](Vampire-Lord-(Tensura-Reincarnated))

### Requirements to evolve into Vampire

Each requirement adds its weight to the evolution progress bar; you can evolve at 100%.

| Requirement | Weight |
|---|---|
| Consume 5 of [Zane Blood](Zane-Blood-(Tensura-Reincarnated)) | 100% |
| Consume 1 of [Zane Blood](Zane-Blood-(Tensura-Reincarnated)) | 100% |

### Evolution tree

```mermaid
flowchart LR
  r0["Cursed Dreadnaught"]
  r1["Cursed Mariner"]
  r2["Dark Lord Dullahan"]
  r3["Davy Jones"]
  r4["Death Knight"]
  r5["Dullahan"]
  r6["Elder Lich"]
  r7["Lich"]
  r8["Lich King"]
  r9["Mage Skeleton"]
  r10["Phantom Corsair"]
  r11["Skeleton Warrior"]
  r12["Skeleton"]
  r13["Zombie"]
  r14["Divine Human"]
  r15["Divine Skeleton"]
  r16["Divine Vampire"]
  r17["Enlightened Human"]
  r18["Ghoul"]
  r19["Human"]
  r20["Human Saint"]
  r21["Spirit Skeleton"]
  r22["Vampire"]
  r23["Vampire Lord"]
  r24["Vampire Overcomer"]
  r25["Wight"]
  r26["Wight King"]
  r0 --> r10
  r1 --> r0
  r4 --> r5
  r5 --> r2
  r6 --> r7
  r7 --> r8
  r9 --> r6
  r10 --> r3
  r11 --> r4
  r12 --> r9
  r12 --> r11
  r13 --> r12
  r15 --> r26
  r16 --> r22
  r17 --> r20
  r18 --> r22
  r18 --> r23
  r19 --> r17
  r19 --> r20
  r19 --> r22
  r20 --> r14
  r21 --> r15
  r21 --> r26
  r22 --> r23
  r22 --> r24
  r23 --> r16
  r23 --> r22
  r24 --> r22
  r24 --> r23
  r25 --> r1
  r25 --> r13
  r25 --> r19
  r25 --> r21
  r25 --> r26
  r26 --> r21
```

## Intrinsic skills

Granted automatically when you become this race.

- ![](assets/icons/tensura/skill/steel_strength.png) [Steel Strength](Steel-Strength-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/shadow_motion.png) [Shadow Motion](Shadow-Motion-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/coercion.png) [Coercion](Coercion-(Tensura-Reincarnated))
- ![](assets/icons/tensura/skill/strength.png) [Strength](Strength-(Tensura-Reincarnated-abilitie))
- ![](assets/icons/tensura/skill/charm.png) [Charm](Charm-(Tensura-Reincarnated))

## Traits

- Cannot heal by eating

## Attribute modifiers

| Attribute | Amount | Operation |
|---|---|---|
| Scale | 0 | add |
| Max Health | 10 | add |
| Max Spiritual Health | 0 | add |
| Attack Damage | 3 | add |
| Attack Speed | 0 | add |
| Knockback Resistance | 0.2 | add |
| Movement Speed | 0 | add |
| Swim Speed Multiplier | 0 | add |

## Stats (config defaults)

Set in [`config/tensura/race/vampire_config.toml`](Tensura-Reincarnated-config-vampire_config).

| Option | Default | Description |
|---|---|---|
| `Vampire.bloodRequirement` | 1 | The amount of Zane Blood consumed to evolve into Vampire from Ghoul. |
| `Vampire.bloodRequirementHuman` | 5 | The amount of Zane Blood consumed to evolve into Vampire from Human. |
| `Vampire.minAura` | 3,000 | Minimal aura. |
| `Vampire.maxAura` | 5,000 | Maximum aura. |
| `Vampire.minMagicule` | 5,000 | Minimal magicule. |
| `Vampire.maxMagicule` | 7,000 | Maximum magicule. |
| `Vampire.size` | 0 | Bonus Size. |
| `Vampire.maxHealth` | 10 | Bonus Max Health. |
| `Vampire.maxSpiritualHealth` | 0 | Bonus Max Spiritual Health. |
| `Vampire.attack` | 3 | Bonus Attack Damage. |
| `Vampire.attackSpeed` | 0 | Bonus Attack Speed. |
| `Vampire.knockbackResistance` | 0.2 | Bonus Knockback Resistance. |
| `Vampire.movementSpeed` | 0 | Bonus Movement Speed. |
| `Vampire.swimSpeed` | 0 | Bonus Swimming Speed Multiplier. |
| `Ghoul.minAura` | 1,000 | Minimal aura. |
| `Ghoul.maxAura` | 2,000 | Maximum aura. |
| `Ghoul.minMagicule` | 2,000 | Minimal magicule. |
| `Ghoul.maxMagicule` | 3,000 | Maximum magicule. |
| `Ghoul.size` | 0 | Bonus Size. |
| `Ghoul.maxHealth` | -6 | Bonus Max Health. |
| `Ghoul.maxSpiritualHealth` | -20 | Bonus Max Spiritual Health. |
| `Ghoul.attack` | 0 | Bonus Attack Damage. |
| `Ghoul.attackSpeed` | -0.5 | Bonus Attack Speed. |
| `Ghoul.knockbackResistance` | 0 | Bonus Knockback Resistance. |
| `Ghoul.movementSpeed` | -0.02 | Bonus Movement Speed. |
| `Ghoul.swimSpeed` | -0.2 | Bonus Swimming Speed Multiplier. |

## Tags

`tensura:races/unable_to_heal_with_food`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/races/vampire/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/races/vampire/)</sub>

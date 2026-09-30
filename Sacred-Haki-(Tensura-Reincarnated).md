# Sacred Haki

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Sacred Haki](assets/icons/tensura/skill/sacred_haki.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:sacred_haki` |
| **Modes** | 2 |
| **Cooldowns (s)** | 3 mastered, 5 otherwise |
| **Activation** | Press, Hold |

</div>

> Strike fear into the hearts of evil and give strength to your allies.

## Modes

| # | Mode |
|---|---|
| 1 | Magicule Release |
| 2 | Magicule Coat |

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Magicule Release | 50 |  |
| Magicule Coat | 100 |  |
| other modes | 0 |  |

## How it works

- Activated by pressing the skill key
- Charged or channelled by holding the skill key
- Triggers when the held key is released
- Adjusted by scrolling while active

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| Movement Speed | -0.95 | multiply total |

## Obtaining

- Can be learned by: [Archangel](Archangel-(Ascension)), [Seraphim](Seraphim-(Ascension)), [Divine Angel](Divine-Angel-(Ascension)), [Fallen Angel](Fallen-Angel-(Ascension)), [Cosmic Deity](Cosmic-Deity-(Ascension)), [Chaotic Deity](Chaotic-Deity-(Ascension)), [6 Tailed Fox](6-Tailed-Fox-(Ascension)), [9 Tailed Fox](9-Tailed-Fox-(Ascension)), [Divine Kitsune](Divine-Kitsune-(Ascension)), [Royal Djinn](Royal-Djinn-(Ascension)), [Wishbound Djinn](Wishbound-Djinn-(Ascension)), [Primordial Djinn](Primordial-Djinn-(Ascension)), [Ascended Djinn](Ascended-Djinn-(Ascension)), [Sovereign Djinn](Sovereign-Djinn-(Ascension)), [Infinite Djinn](Infinite-Djinn-(Ascension)), [Omniversal Djinn](Omniversal-Djinn-(Ascension)), [Monkey King](Monkey-King-(Ascension)), [Divine King](Divine-King-(Ascension)), [Sun Wukong](Sun-Wukong-(Ascension))
- Acquisition checks: [Hero Haki](Hero-Haki-(Tensura-Reincarnated))

## Related

- **Related skills:** [Hero Haki](Hero-Haki-(Tensura-Reincarnated))
- **Effects:** [Haki Coat](Haki-Coat-(Tensura-Reincarnated))
- **Summons / entities:** Sacred Haki
- **Referenced by:** [Hero Haki](Hero-Haki-(Tensura-Reincarnated))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `SacredHaki.epAcquirement` | 200,000 | EP Requirement for Learning. |
| `SacredHaki.magiculeCost` | 50 | Magicule Cost to activate Magicule Release. |
| `SacredHaki.magiculeCostCoat` | 100 | Magicule Cost to activate Haki Coat. |
| `SacredHaki.coatDuration` | 2,400 | The duration in tick of the Haki Coat when activated. |
| `SacredHaki.epDifferenceMultiplier` | 0.5 | The EP difference multiplier for each Fear Level. |
| `SacredHaki.healHP` | 60 | The amount of HP to heal allies every 5 seconds. |
| `Haki.speedMultiplier` | 0.05 | Activation Speed Multiplier when activated. |
| `Haki.epAcquirement` | 100,000 | EP Requirement for Learning. |
| `Haki.magiculeCost` | 25 | Magicule Cost to activate. |
| `Haki.speedMultiplier` | 0.05 | Activation Speed Multiplier when activated. |
| `Haki.speedMultiplierMastered` | 0.1 | Activation Speed Multiplier when activated with mastery. |
| `Haki.hakiRadius` | 15 | The attack radius of the haki in blocks. |
| `Haki.epDifferenceMultiplier` | 0.25 | The EP difference multiplier for each Fear Level. |
| `Haki.fearDuration` | 200 | The duration in tick of the Fear effect when applied. |
| `Haki.cooldown` | 5 | The cooldown in second of the haki. |
| `Haki.cooldownMastered` | 3 | The cooldown in second of the haki when mastered. |

Set in [`config/tensura/ability/ability_config.toml`](Tensura-Reincarnated-config-ability_config).

| Option | Default | Description |
|---|---|---|
| `Mastery.masteryHoldTick` | 60 | How long in tick the user need to hold down an ability to gain a mastery point for holding abilities. |
| `Mastery.masteryPoint` | 1 | The base value of how many mastery points the player gains when using an ability - Only applies for new players when changed cus this is an attribute. |
| `Mastery.masteryHitMultiplier` | 2 | The multiplier of mastery point the player gains when the ability hit a target. |
| `Mastery.masteryKillMultiplier` | 2 | The multiplier of mastery point the player gains when the ability kills a target. |
| `Mastery.masteryHoldTick` | 60 | How long in tick the user need to hold down an ability to gain a mastery point for holding abilities. |
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |

## Tags

`tensura:skills/extra_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/sacred-haki/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/sacred-haki/)</sub>

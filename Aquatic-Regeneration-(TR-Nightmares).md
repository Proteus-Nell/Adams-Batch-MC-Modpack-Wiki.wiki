# Aquatic Regeneration

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Intrinsic Skills](TR-Nightmares-Intrinsic-Skills)</small>

<div class="infobox">

| | |
|---|---|
| **Type** | Intrinsic Skill |
| **ID** | `trnightmare:aquatic_regeneration` |
| **Activation** | Toggle |

</div>

> An intrinsic skill that rapidly restores health while in or near water.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | 50 or 100 |  |

## How it works

- Can be toggled on and off
- Has a continuous (per-tick) effect

## Related

- **Effects:** [Self-Regeneration](Self-Regeneration-(Tensura-Reincarnated))

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_intrinsic.toml`](TR-Nightmares-config-nightmare_intrinsic).

| Option | Default | Description |
|---|---|---|
| `AquaticRegeneration.magiculeCost` | 100 | Base Magicule Cost to activate. |
| `AquaticRegeneration.regenLevel` | 3 | The level of the self-regeneration effect. |
| `AquaticRegeneration.regenLevelMastered` | 4 | The level of the self-regeneration effect when mastered. |

Set in [`config/tensura/ability/ability_config.toml`](Tensura-Reincarnated-config-ability_config).

| Option | Default | Description |
|---|---|---|
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |
| `Mastery.masteryPoint` | 1 | The base value of how many mastery points the player gains when using an ability - Only applies for new players when changed cus this is an attribute. |
| `Mastery.masteryHitMultiplier` | 2 | The multiplier of mastery point the player gains when the ability hit a target. |
| `Mastery.masteryKillMultiplier` | 2 | The multiplier of mastery point the player gains when the ability kills a target. |
| `Mastery.masteryHoldTick` | 60 | How long in tick the user need to hold down an ability to gain a mastery point for holding abilities. |
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/intrinsic-skills/aquatic-regeneration/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/intrinsic-skills/aquatic-regeneration/)</sub>

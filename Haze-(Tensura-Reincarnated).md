# Haze

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Battlewill](Tensura-Reincarnated-Battlewill)</small>

<div class="infobox">

![Haze](assets/icons/tensura/skill/haze.png)

| | |
|---|---|
| **Type** | Battlewill |
| **ID** | `tensura:haze` |
| **Kind** | Utility |
| **Activation** | Toggle, Press, Hold |

</div>

> Wrap yourself in a cloak of aura concealing yourself from even the most heightened of senses.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always |  | 20 |

## How it works

- Can be toggled on and off
- Activated by pressing the skill key
- Charged or channelled by holding the skill key
- Has a continuous (per-tick) effect

## Obtaining

- Acquisition checks: [Formhide](Formhide-(Tensura-Reincarnated))

## Related

- **Related skills:** [Formhide](Formhide-(Tensura-Reincarnated))
- **Effects:** [Presence Concealment](Presence-Concealment-(Tensura-Reincarnated))
- **Referenced by:** [Formhide](Formhide-(Tensura-Reincarnated)), [｢ Amaterasu, Lord of Shimmering Flames ｣](Amaterasu-Lord-of-Shimmering-Flames-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/tensura/ability/battlewill_config.toml`](Tensura-Reincarnated-config-battlewill_config).

| Option | Default | Description |
|---|---|---|
| `Haze.auraCost` | 20 | Aura Cost to activate. |
| `Haze.concealment` | 2 | The Presence Concealment level when activated. |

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

`tensura:skills/battlewill`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/battlewill/haze/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/battlewill/haze/)</sub>

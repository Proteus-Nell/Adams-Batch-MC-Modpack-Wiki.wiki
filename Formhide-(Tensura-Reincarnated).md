# Formhide

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Battlewill](Tensura-Reincarnated-Battlewill)</small>

<div class="infobox">

![Formhide](assets/icons/tensura/skill/formhide.png)

| | |
|---|---|
| **Type** | Battlewill |
| **ID** | `tensura:formhide` |
| **Kind** | Utility |
| **Activation** | Hold |

</div>

> Match your aura to the surroundings, which makes you imperceptible.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always |  | 15 |

## How it works

- Charged or channelled by holding the skill key
- Does something when mastered

## Obtaining

- Sold by dwarf traders (medium manual)
- Listed in the `battlewillManualList` config option (config/tensura/ability/ability_config.toml): List of Battlewills that can be randomly obtained from using the Battlewill Manual.

## Related

- **Related skills:** [Haze](Haze-(Tensura-Reincarnated))
- **Effects:** [Presence Concealment](Presence-Concealment-(Tensura-Reincarnated))
- **Referenced by:** [Haze](Haze-(Tensura-Reincarnated))

## Stats (config defaults)

Set in [`config/tensura/ability/battlewill_config.toml`](Tensura-Reincarnated-config-battlewill_config).

| Option | Default | Description |
|---|---|---|
| `Formhide.auraCost` | 15 | Aura Cost to activate. |
| `Formhide.concealment` | 1 | The Presence Concealment level when activated. |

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

`tensura:skills/battlewill`, `tensura:skills/medium_manual_dwarf_trade`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/battlewill/formhide/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/battlewill/formhide/)</sub>

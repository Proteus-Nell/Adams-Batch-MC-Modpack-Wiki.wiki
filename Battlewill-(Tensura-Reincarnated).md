# Battlewill

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Battlewill](Tensura-Reincarnated-Battlewill)</small>

<div class="infobox">

![Battlewill](assets/icons/tensura/skill/battlewill.png)

| | |
|---|---|
| **Type** | Battlewill |
| **ID** | `tensura:battlewill` |
| **Kind** | Utility |
| **Activation** | Hold |

</div>

> Channel your will, converting magicules into aura.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always |  | 200 |

## How it works

- Charged or channelled by holding the skill key

## Obtaining

- Listed in the `battlewillManualList` config option (config/tensura/ability/ability_config.toml): List of Battlewills that can be randomly obtained from using the Battlewill Manual.

## Related

- **Referenced by:** [Maximum Will](Maximum-Will-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/tensura/ability/battlewill_config.toml`](Tensura-Reincarnated-config-battlewill_config).

| Option | Default | Description |
|---|---|---|
| `Battlewill.auraCost` | 200 | Aura Cost to learn (before multiplier). |
| `Battlewill.percentage` | 1 | How much percentage of Magicule gets converted into Aura each 30 ticks (doubled when Mastered). |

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

`tensura:skills/battlewill`, `tensura:skills/rare_manual_dwarf_trade`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/battlewill/battlewill/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/battlewill/battlewill/)</sub>

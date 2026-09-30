# Sense Heat Source

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Sense Heat Source](assets/icons/tensura/skill/sense_heat_source.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:sense_heat_source` |
| **Activation** | Toggle, Press |

</div>

> Highlights entities that generate heat nearby.

## How it works

- Can be toggled on and off
- Activated by pressing the skill key
- Has a continuous (per-tick) effect
- Does something when first learned

## Obtaining

- Innate to mobs: [Hover Lizard](Hover-Lizard-(Tensura-Reincarnated)), [Leech Lizard](Leech-Lizard-(Tensura-Reincarnated)), [Tempest Serpent](Tempest-Serpent-(Tensura-Reincarnated-mob))

## Related

- **Related skills:** [Sense Soundwave](Sense-Soundwave-(Tensura-Reincarnated)), [Magic Sense](Magic-Sense-(Tensura-Reincarnated)), [Universal Perception](Universal-Perception-(Tensura-Reincarnated))
- **Summons / entities:** Tensura
- **Referenced by:** [Magic Sense](Magic-Sense-(Tensura-Reincarnated)), [Sense Soundwave](Sense-Soundwave-(Tensura-Reincarnated))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `SenseHeatSource.heatRadius` | 20 | The radius in block that mobs and blocks around the user will be detected by heat sense. |

Set in [`config/tensura/ability/ability_config.toml`](Tensura-Reincarnated-config-ability_config).

| Option | Default | Description |
|---|---|---|
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |
| `Mastery.masteryPoint` | 1 | The base value of how many mastery points the player gains when using an ability - Only applies for new players when changed cus this is an attribute. |
| `Mastery.masteryHitMultiplier` | 2 | The multiplier of mastery point the player gains when the ability hit a target. |
| `Mastery.masteryKillMultiplier` | 2 | The multiplier of mastery point the player gains when the ability kills a target. |
| `Mastery.masteryHoldTick` | 60 | How long in tick the user need to hold down an ability to gain a mastery point for holding abilities. |
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |

## Tags

`tensura:skills/extra_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/sense-heat-source/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/sense-heat-source/)</sub>

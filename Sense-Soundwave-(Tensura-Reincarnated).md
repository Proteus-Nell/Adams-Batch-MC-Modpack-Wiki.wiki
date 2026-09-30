# Sense Soundwave

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Sense Soundwave](assets/icons/tensura/skill/sense_soundwave.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:sense_soundwave` |
| **Activation** | Toggle |

</div>

> Empower your ears to precisely locate any nearby entities.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | 0 |  |

## How it works

- Can be toggled on and off
- Has a continuous (per-tick) effect
- Does something when first learned

## Obtaining

- Listed in the `intrinsicSkills` config option (config/mysticism/race/sculk_config.toml): The list of intrinsic skills that the race gets.

## Related

- **Related skills:** [Sense Heat Source](Sense-Heat-Source-(Tensura-Reincarnated)), [Magic Sense](Magic-Sense-(Tensura-Reincarnated)), [Universal Perception](Universal-Perception-(Tensura-Reincarnated))
- **Summons / entities:** Tensura
- **Referenced by:** [Danger Sense](Danger-Sense-(Tensura-Reincarnated)), [Magic Sense](Magic-Sense-(Tensura-Reincarnated)), [Sense Heat Source](Sense-Heat-Source-(Tensura-Reincarnated))

## Stats (config defaults)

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

`tensura:skills/extra_skills`, `tensura:skills/sound_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/sense-soundwave/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/sense-soundwave/)</sub>

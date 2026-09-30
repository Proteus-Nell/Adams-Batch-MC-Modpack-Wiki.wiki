# Poison

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Common Skills](Tensura-Reincarnated-Common-Skills)</small>

<div class="infobox">

![Poison](assets/icons/tensura/skill/poison.png)

| | |
|---|---|
| **Type** | Common Skill |
| **ID** | `tensura:poison` |
| **Activation** | Passive |

</div>

> Empower your attacks with the effect of Poison, toggleable when mastered.

## How it works

- Triggers on melee contact

## Obtaining

- Innate to mobs: [Aqua Frog](Aqua-Frog-(Tensura-Reincarnated)), [Army Wasp](Army-Wasp-(Tensura-Reincarnated)), [Phantaspore](Phantaspore-(Tensura-Reincarnated))
- Listed in the `intrinsicSkills` config option (config/nightmare/race/axolotl/salamander_config.toml): List of skills obtained by this race.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/scorpion_config.toml): The list of intrinsic skills that the race gets.

## Related

- **Effects:** [Fatal Poison](Fatal-Poison-(Tensura-Reincarnated))
- **Summons / entities:** [Black Spider](Black-Spider-(Tensura-Reincarnated))
- **Referenced by:** [Lethal Poison](Lethal-Poison-(Tensura-Mysticism))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/common_config.toml`](Tensura-Reincarnated-config-common_config).

| Option | Default | Description |
|---|---|---|
| `Poison.spiderEyeAcquirement` | 100 | Spider Eye eaten Optional Requirement for Learning. |
| `Poison.spiderAcquirement` | 100 | Black Spider beaten Optional Requirement for Learning. |
| `Poison.poisonDuration` | 200 | The duration in tick of the Poison effect. |
| `Poison.poisonLevel` | 1 | The level of the Poison effect. |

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

`tensura:skills/common_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/common-skills/poison/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/common-skills/poison/)</sub>

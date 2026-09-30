# Flame Manipulation

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Flame Manipulation](assets/icons/tensura/skill/flame_manipulation.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:flame_manipulation` |
| **Activation** | Toggle, Press, Hold |

</div>

> Boosts the power of fire abilities by a decent amount.

## How it works

- Can be toggled on and off
- Activated by pressing the skill key
- Charged or channelled by holding the skill key
- Triggers on melee contact
- Does something when mastered

## Obtaining

- Intrinsic skill of: [Lower-Class Demon](Lower-Class-Demon-(TR-Nightmares))
- Can be learned by: [Mage Skeleton](Mage-Skeleton-(Ascension)), [Elder Lich](Elder-Lich-(Ascension)), [Lich](Lich-(Ascension)), [Lich King](Lich-King-(Ascension))
- Innate to mobs: [Ifrit](Ifrit-(Tensura-Reincarnated-mob)), [Salamander](Salamander-(Tensura-Reincarnated)), [Shizu](Shizu-(Tensura-Reincarnated))
- Listed in the `intrinsicPool` config option (config/nightmare/race/demon_clan_config.toml): List of intrinsic skills Lower Class Demon can randomly receive.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/direwolf/direwolf_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/direwolf/special_direwolf_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/ant_config.toml): The list of intrinsic skills that the race gets.

## Related

- **Related skills:** [Heat Wave](Heat-Wave-(Tensura-Reincarnated)), [Flame Domination](Flame-Domination-(Tensura-Reincarnated))
- **Effects:** [Black Burn](Black-Burn-(Tensura-Reincarnated))
- **Summons / entities:** Tensura, [Flame Breath](Flame-Breath-(Tensura-Reincarnated)), Black Flame Breath
- **Referenced by:** [Black Flame](Black-Flame-(Tensura-Reincarnated)), [Flame Domination](Flame-Domination-(Tensura-Reincarnated)), [Fire Blessing](Fire-Blessing-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `FlameManipulation.fireSkillAcquirement` | 3 | The number of mastered fire skills needed to learn Flame Manipulation. |
| `FlameManipulation.dominationEpAcquirement` | 400,000 | EP Requirement for to learn Domination. |
| `FlameManipulation.resistDegradationAcquirement` | 800,000 | EP Requirement for to use Resist Degradation when mastered. |
| `FlameManipulation.manipulationBoost` | 1.5 | The Flame Damage Boost when activated Manipulation. |
| `FlameManipulation.dominationBoost` | 3 | The Flame Damage Boost when activated Domination. |
| `FlameManipulation.manipulationBurnTick` | 100 | How long in tick that the target will be set on fire when attacked with Manipulation's Coating (doubled with Mastery). |
| `FlameManipulation.dominationBurnTick` | 200 | How long in tick that the target will be set on fire when attacked with Domination's Coating (doubled with Mastery). |
| `FlameManipulation.breathDamage` | 8 | The damage of the Fire Breath when activated. |
| `FlameManipulation.breathDamageMastered` | 20 | The damage of the Fire Breath when activated with Mastery. |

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

`tensura:skills/elemental_manipulation`, `tensura:skills/extra_skills`, `tensura:skills/flame_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/flame-manipulation/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/flame-manipulation/)</sub>

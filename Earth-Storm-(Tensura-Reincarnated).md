# Earth Storm

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Spiritual Magic](Tensura-Reincarnated-Spiritual-Magic)</small>

<div class="infobox">

![Earth Storm](assets/icons/tensura/skill/earth_storm.png)

| | |
|---|---|
| **Type** | Spiritual Magic |
| **ID** | `tensura:earth_storm` |
| **Element** | Earth |
| **Max mastery** | 100 / 500 / 1,000 / 10,000 |
| **Activation** | Hold |

</div>

> Summons a viscous sandstorm and falling rocks around you.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | 5,000 |  |

## How it works

- Charged or channelled by holding the skill key

## Obtaining

- Innate to mobs: [Gazel Dwargo](Gazel-Dwargo-(Tensura-Reincarnated))
- Removed and re-rolled when you change race

## Stats (config defaults)

Set in [`config/tensura/ability/magic/spiritual_config.toml`](Tensura-Reincarnated-config-spiritual_config).

| Option | Default | Description |
|---|---|---|
| `EarthStorm.castTime` | 120 | Cast time in tick. |
| `EarthStorm.castTimeMastered` | 120 | Cast time in tick when mastered. |
| `EarthStorm.magiculeCost` | 5,000 | Magicule Cost to cast. |
| `EarthStorm.radius` | 5 | The radius in block of the magic. |
| `EarthStorm.stormDamage` | 20 | The damage of the magic. |
| `EarthStorm.levitationChance` | 0.3 | The chance for targets to be affected by Levitation. |
| `EarthStorm.levitationLevel` | 1 | The level of the Levitation effect. |
| `EarthStorm.levitationDuration` | 40 | The duration in tick of the Levitation effect. |
| `EarthStorm.stormDuration` | 300 | The max duration in tick that the magic can be used. |
| `EarthStorm.stormDurationMastered` | 600 | The max duration in tick that the magic can be used with mastery. |

Set in [`config/tensura/ability/magic_config.toml`](Tensura-Reincarnated-config-magic_config).

| Option | Default | Description |
|---|---|---|
| `SpiritualMagic.masteryLesser` | 100 | The max amount of mastery point for Lesser Spiritual Magic. |
| `SpiritualMagic.masteryLesser` | 100 | The max amount of mastery point for Lesser Spiritual Magic. |
| `SpiritualMagic.masteryMedium` | 500 | The max amount of mastery point for Medium Spiritual Magic. |
| `SpiritualMagic.masteryGreater` | 1,000 | The max amount of mastery point for Greater Spiritual Magic. |
| `SpiritualMagic.masteryLord` | 10,000 | The max amount of mastery point for Lord Spiritual Magic. |

## Tags

`tensura:skills/reset_with_race`, `tensura:skills/spiritual_magic`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/spiritual-magic/earth-storm/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/spiritual-magic/earth-storm/)</sub>

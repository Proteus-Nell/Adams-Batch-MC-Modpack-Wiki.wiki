# Wind Cutter

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Aspectual Magic](Tensura-Reincarnated-Aspectual-Magic)</small>

<div class="infobox">

![Wind Cutter](assets/icons/tensura/skill/wind_cutter.png)

| | |
|---|---|
| **Type** | Aspectual Magic |
| **ID** | `tensura:wind_cutter` |
| **Element** | Wind |
| **Max mastery** | 100 |
| **Activation** | Hold |

</div>

> Fire concentrated blades of wind toward targets.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | 500 |  |

## How it works

- Triggers when the held key is released

## Obtaining

- Innate to mobs: [Lesser Daemon](Lesser-Daemon-(Tensura-Reincarnated))
- Can appear in common tomes in ruined wizard towers
- Sold by dwarf traders (low basic tome)
- Listed in the `learnableMagics` config option (config/tensura/race/daemon_config.toml): List of Magics that players automatically get as learnable.

## Related

- **Related skills:** [Wind Blade](Wind-Blade-(Tensura-Reincarnated))
- **Referenced by:** [Tornado Blade](Tornado-Blade-(Tensura-Reincarnated))

## Stats (config defaults)

Set in [`config/tensura/ability/magic/aspectual_config.toml`](Tensura-Reincarnated-config-aspectual_config).

| Option | Default | Description |
|---|---|---|
| `WindCutter.castTime` | 40 | Cast time in tick. |
| `WindCutter.castTimeMastered` | 30 | Cast time in tick when mastered. |
| `WindCutter.magiculeCost` | 500 | Magicule Cost to cast. |
| `WindCutter.magicDamage` | 30 | The magic damage of the wind cutter. |
| `WindCutter.windDamage` | 10 | The wind damage of the wind cutter. |

Set in [`config/tensura/ability/magic_config.toml`](Tensura-Reincarnated-config-magic_config).

| Option | Default | Description |
|---|---|---|
| `AspectualMagic.masteryLow` | 100 | The max amount of mastery point for Low Aspectual Magic. |
| `AspectualMagic.masterySummoning` | 200 | The max amount of mastery point for Summoning Magic. |
| `AspectualMagic.masteryLow` | 100 | The max amount of mastery point for Low Aspectual Magic. |
| `AspectualMagic.masteryMedium` | 300 | The max amount of mastery point for Medium Aspectual Magic. |
| `AspectualMagic.masteryHigh` | 700 | The max amount of mastery point for High Aspectual Magic. |
| `AspectualMagic.masteryGreat` | 1,500 | The max amount of mastery point for Great Aspectual Magic. |

## Tags

`tensura:skills/aspectual_magic`, `tensura:skills/common_tome_ruined_wizard_tower`, `tensura:skills/low_basic_tome_dwarf_trade`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/aspectual-magic/wind-cutter/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/aspectual-magic/wind-cutter/)</sub>

# Burden

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Aspectual Magic](Tensura-Reincarnated-Aspectual-Magic)</small>

<div class="infobox">

![Burden](assets/icons/tensura/skill/burden.png)

| | |
|---|---|
| **Type** | Aspectual Magic |
| **ID** | `tensura:burden` |
| **Element** | Gravity |
| **Max mastery** | 100 |
| **Activation** | Hold |

</div>

> Shoot energy projectiles that increase the target's gravity.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | 50 |  |

## How it works

- Triggers when the held key is released

## Obtaining

- Sold by dwarf traders (low upgraded tome)
- Can appear in uncommon tomes in buried wizard towers
- Listed in the `learnableMagics` config option (config/tensura/race/daemon_config.toml): List of Magics that players automatically get as learnable.
- Listed in the `effectToRemove` config option (config/tensura/ability/battlewill_config.toml): The List of harmful effects that get removed upon activation.
- Listed in the `effectImmunities` config option (config/nightmare/ability/skill/nightmare_unique.toml): List of effects stopped by Force.

## Related

- **Summons / entities:** Gravity Sphere
- **Referenced by:** [Magma Surge](Magma-Surge-(Tensura-Reincarnated)), [Earth Jail](Earth-Jail-(Tensura-Reincarnated)), [Oppressor](Oppressor-(Tensura-Reincarnated)), [Reverser](Reverser-(Tensura-Reincarnated)), [Survivor](Survivor-(Tensura-Reincarnated)), [Earth Transform](Earth-Transform-(Tensura-Reincarnated)), [Abnormal Condition Resistance](Abnormal-Condition-Resistance-(Tensura-Reincarnated)), [Abnormal Condition Nullification](Abnormal-Condition-Nullification-(Tensura-Reincarnated)), [Gravity Attack Nullification](Gravity-Attack-Nullification-(Tensura-Reincarnated)), [Imaginator](Imaginator-(TR-Nightmares)), [｢ Mammon, Lord of Greed ｣](Mammon-Lord-of-Greed-(TR-Nightmares)), [Gravity Well](Gravity-Well-(Elite-Tensura)), [Naberius](Naberius-(TensuraMoreSkills)), [Caedros, God of Conquest](Caedros-God-of-Conquest-(TensuraMoreSkills)), [Pain, Lord of Six Paths](Pain-Lord-of-Six-Paths-(TensuraMoreSkills)), [Gravity Flux](Gravity-Flux-(Tensura-Mysticism)), [Coalescence](Coalescence-(Tensura-Mysticism)), [Melancholy](Melancholy-(Tensura-Mysticism)), [Restricted](Restricted-(Tensura-Mysticism))

## Stats (config defaults)

Set in [`config/tensura/ability/magic/aspectual_config.toml`](Tensura-Reincarnated-config-aspectual_config).

| Option | Default | Description |
|---|---|---|
| `Burden.castTime` | 80 | Cast time in tick. |
| `Burden.magiculeCost` | 50 | Magicule Cost to cast. |
| `Burden.burdenLevel` | 3 | The level of the Burden effect of the projectile. |
| `Burden.burdenDuration` | 600 | The duration in tick of the Burden effect of the projectile. |
| `Burden.slownessLevel` | 2 | The level of the Slowness effect of the projectile when mastered. |
| `Burden.slownessDuration` | 600 | The duration in tick of the Slowness effect of the projectile when mastered. |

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

`tensura:skills/aspectual_magic`, `tensura:skills/low_upgraded_tome_dwarf_trade`, `tensura:skills/uncommon_tome_buried_wizard_tower`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/aspectual-magic/burden/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/aspectual-magic/burden/)</sub>

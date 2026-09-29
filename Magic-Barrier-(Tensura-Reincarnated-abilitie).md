# Magic Barrier

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Aspectual Magic](Tensura-Reincarnated-Aspectual-Magic)</small>

<div class="infobox">

![Magic Barrier](assets/icons/tensura/skill/magic_barrier.png)

| | |
|---|---|
| **Type** | Aspectual Magic |
| **ID** | `tensura:magic_barrier` |
| **Element** | Barrier |
| **Max mastery** | 300 |
| **Activation** | Hold |

</div>

> Coat the caster with a Magic Barrier with the strength based on Health.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | max(2,000, base max MP × 0.05) |  |

## How it works

- Triggers when the held key is released

## Obtaining

- Innate to mobs: [Greater Daemon](Greater-Daemon-(Tensura-Reincarnated))
- Sold by dwarf traders (medium rare tome)
- Can appear in rare tomes in buried wizard towers
- Listed in the `learnableMagics` config option (config/tensura/race/daemon_config.toml): List of Magics that players automatically get as learnable.

## Related

- **Referenced by:** [Reinforced Barrier](Reinforced-Barrier-(Tensura-Reincarnated)), [Pain, Lord of Six Paths](Pain-Lord-of-Six-Paths-(TensuraMoreSkills)), [Axiom, Lord of Reflected Judgment](Axiom-Lord-of-Reflected-Judgment-(TensuraMoreSkills))

## Stats (config defaults)

Set in [`config/tensura/ability/magic/aspectual_config.toml`](Tensura-Reincarnated-config-aspectual_config).

| Option | Default | Description |
|---|---|---|
| `MagicBarrier.castTime` | 160 | Cast time in tick. |
| `MagicBarrier.magiculeMultiplierCost` | 0.05 | The multiplier of the caster's Max Magicule to be calculated for the Magicule Cost to cast. |
| `MagicBarrier.minCost` | 2,000 | Minimum Magicule Cost to cast. |
| `MagicBarrier.barrierThreshold` | 0.1667 | The multiplier of the caster's HP to be the magic damage threshold for the Barrier effect. |
| `MagicBarrier.belowReduction` | 0.1667 | The multiplier of the caster's HP to be reduced from the magic damage taken when the damage is below the threshold. |
| `MagicBarrier.aboveReduction` | 0.0833 | The multiplier of the caster's HP to be reduced from the magic damage taken when the damage is above the threshold. |
| `MagicBarrier.barrierThresholdMastered` | 0.2 | The multiplier of the caster's HP to be the magic damage threshold for the Barrier effect when mastered. |
| `MagicBarrier.belowReductionMastered` | 0.2 | The multiplier of the caster's HP to be reduced from the magic damage taken when the damage is below the threshold when mastered. |
| `MagicBarrier.aboveReductionMastered` | 0.1 | The multiplier of the caster's HP to be reduced from the magic damage taken when the damage is above the threshold when mastered. |
| `MagicBarrier.barrierDuration` | 200 | The duration in tick of the Barrier effect. |
| `MagicBarrier.barrierDurationMastered` | 400 | The duration in tick of the Barrier effect when mastered. |

Set in [`config/tensura/ability/magic_config.toml`](Tensura-Reincarnated-config-magic_config).

| Option | Default | Description |
|---|---|---|
| `AspectualMagic.masteryMedium` | 300 | The max amount of mastery point for Medium Aspectual Magic. |
| `AspectualMagic.masterySummoning` | 200 | The max amount of mastery point for Summoning Magic. |
| `AspectualMagic.masteryLow` | 100 | The max amount of mastery point for Low Aspectual Magic. |
| `AspectualMagic.masteryMedium` | 300 | The max amount of mastery point for Medium Aspectual Magic. |
| `AspectualMagic.masteryHigh` | 700 | The max amount of mastery point for High Aspectual Magic. |
| `AspectualMagic.masteryGreat` | 1,500 | The max amount of mastery point for Great Aspectual Magic. |

## Tags

`tensura:skills/aspectual_magic`, `tensura:skills/medium_rare_tome_dwarf_trade`, `tensura:skills/rare_tome_buried_wizard_tower`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/aspectual-magic/magic-barrier/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/aspectual-magic/magic-barrier/)</sub>

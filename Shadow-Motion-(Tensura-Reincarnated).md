# Shadow Motion

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Shadow Motion](assets/icons/tensura/skill/shadow_motion.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:shadow_motion` |
| **Modes** | 3 |
| **Activation** | Press, Hold |

</div>

> Melt into the shadows and move unseen by all but the most keen observers.

## Modes

| # | Mode |
|---|---|
| 1 | Mode 1 |
| 2 | Shadow Step |
| 3 | Shadow Storage |

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Mode 1 | 10 |  |
| Shadow Step | 200 |  |
| other modes | 0 |  |

## How it works

- Activated by pressing the skill key
- Charged or channelled by holding the skill key

## Obtaining

- Intrinsic skill of: [Vampire](Vampire-(Tensura-Reincarnated)), [Vampire Overcomer](Vampire-Overcomer-(Tensura-Reincarnated)), [Vampire Lord](Vampire-Lord-(Tensura-Reincarnated)), [Divine Vampire](Divine-Vampire-(Tensura-Reincarnated)), [Corrupted Dragonkin](Corrupted-Dragonkin-(Ascension)), [Corrupted Dragon](Corrupted-Dragon-(Ascension)), [Cursed Dragon](Cursed-Dragon-(Ascension)), [Demonic Dragon](Demonic-Dragon-(Ascension)), [Demon Dragon God](Demon-Dragon-God-(Ascension))
- Listed in the `intrinsicPool` config option (config/nightmare/race/chimera_config.toml): List of intrinsic skills Golden Chimera can randomly receive.
- Listed in the `intrinsicPool` config option (config/nightmare/race/chimera_config.toml): List of intrinsic skills Chimera Lord can randomly receive.
- Listed in the `intrinsicPool` config option (config/nightmare/race/chimera_config.toml): List of intrinsic skills Divine Chimera can randomly receive.
- Listed in the `intrinsicSkills` config option (config/nightmare/race/scholar_config.toml): List of skills obtained by this race.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/direwolf/direwolf_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/direwolf/special_direwolf_config.toml): The list of intrinsic skills that the race gets.

## Related

- **Effects:** [Rest](Rest-(Tensura-Reincarnated)), [Shadow Step](Shadow-Step-(Tensura-Reincarnated))
- **Items:** [Shadow Storage](Shadow-Storage-(Tensura-Reincarnated))
- **Referenced by:** [Night Cloak](Night-Cloak-(TR-Nightmares)), [Satella](Satella-(TensuraMoreSkills))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `ShadowMotion.magiculeCost` | 10 | Magicule Cost to activate Default Mode. |
| `ShadowMotion.magiculeCostStep` | 200 | Magicule Cost to activate Shadow Step. |
| `ShadowMotion.stepRange` | 20 | The maximum range in block of Shadow Step. |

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

`tensura:skills/extra_skills`, `tensura:skills/space_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/shadow-motion/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/shadow-motion/)</sub>

# Mimicry

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Extra Skills](TR-Nightmares-Extra-Skills)</small>

<div class="infobox">

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `trnightmare:mimicry` |
| **Modes** | 2 |
| **Activation** | Press |

</div>

> Analyze living entities, then mimic learned forms and end the mimicry when needed.

## Modes

| # | Mode |
|---|---|
| 1 | Mimicry |
| 2 | End Mimicry |

## How it works

- Activated by pressing the skill key

## Obtaining

- Listed in the `blacklistedIds` config option (config/nightmare/ability/skill/nightmare_extra.toml): Skill ids that are banned from being transferred through Food Chain.

## Related

- **Related skills:** [Predator](Predator-(Tensura-Reincarnated)), [Gluttony](Gluttony-(Tensura-Reincarnated)), [｢ Beelzebuth, Lord of Gluttony ｣](Beelzebuth-Lord-of-Gluttony-(TR-Nightmares))
- **Referenced by:** [Universal Shapeshift](Universal-Shapeshift-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_extra.toml`](TR-Nightmares-config-nightmare_extra).

| Option | Default | Description |
|---|---|---|
| `Mimicry.mimicryEpMaxDifference` | 0.3 | Maximum EP difference allowed between you and the target to analyze/mimic (fraction). |
| `Mimicry.mimicryAllowUniqueAndUltimate` | false | Allow Mimicry to copy Unique and Ultimate skills when enabled. |
| `Mimicry.learnRequired` | 100 | Number of learn points required to fully analyze a target (matches other imitator/artist configs). |
| `Mimicry.allowedSkillIds` | "tensura:predator", "tensura:gluttony", "tensura:beelzebuth" | Skill ids that are allowed to mimic. |

## Tags

`tensura:skills/no_plundering`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/extra-skills/mimicry/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/extra-skills/mimicry/)</sub>

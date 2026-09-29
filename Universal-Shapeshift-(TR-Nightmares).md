# Universal Shapeshift

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Extra Skills](TR-Nightmares-Extra-Skills)</small>

<div class="infobox">

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `trnightmare:universal_shapeshift` |
| **Modes** | 5 |
| **Cooldowns (s)** | 1,200 |
| **Activation** | Press, Hold |

</div>

> A mastered form of Mimicry that grants full control over one's shape and presence.

## Modes

| # | Mode |
|---|---|
| 1 | Form Manipulation |
| 2 | Discover |
| 3 | Shapeshift |
| 4 | Size Manipulation |
| 5 | Chimera Transformation |

## How it works

- Activated by pressing the skill key
- Charged or channelled by holding the skill key
- Triggers when the held key is released
- Does something when first learned

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| scaleAttr | mod | multiply total |

## Related

- **Related skills:** [Gluttony](Gluttony-(Tensura-Reincarnated)), [Mimicry](Mimicry-(TR-Nightmares)), [｢ Beelzebuth, Lord of Gluttony ｣](Beelzebuth-Lord-of-Gluttony-(TR-Nightmares)), [｢ Azathoth, God of The Void ｣](Azathoth-God-of-The-Void-(TR-Nightmares))
- **Effects:** [Chimera Form](Chimera-Form-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_extra.toml`](TR-Nightmares-config-nightmare_extra).

| Option | Default | Description |
|---|---|---|
| `UniversalShapeshift.learnRequired` | 5 | Learn-progress required per discover pulse. |
| `UniversalShapeshift.allowUniqueAndUltimate` | false | Whether unique/ultimate skills can be copied. |
| `UniversalShapeshift.chimeraDuration` | 6,000 | Chimera Transformation duration in ticks (non-mastered). |
| `UniversalShapeshift.chimeraDurationMastered` | 7,200 | Chimera Transformation duration in ticks (mastered). |
| `UniversalShapeshift.chimeraCooldown` | 24,000 | Chimera Transformation cooldown in ticks. |

## In-game messages

<details><summary>Show 6 messages</summary>

- Chimera Transformation activated!
- Chimera Transformation is on cooldown.
- Requires mastery and Gluttony, Beelzebuth, or Azathoth.
- Scale set to %s%%
- Form Manipulation: ON
- Form Manipulation: OFF

</details>

## Tags

`tensura:skills/no_plundering`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/extra-skills/universal-shapeshift/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/extra-skills/universal-shapeshift/)</sub>

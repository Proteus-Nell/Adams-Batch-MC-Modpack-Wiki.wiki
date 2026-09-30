# Glorious

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Unique Skills](TR-Nightmares-Unique-Skills)</small>

<div class="infobox">

![Glorious](assets/icons/trnightmare/skill/glorious.png)

| | |
|---|---|
| **Type** | Unique Skill |
| **ID** | `trnightmare:glorious` |
| **Activation** | Toggle |

</div>

> You shan't take severing damage, and forever will you heal.

## How it works

- Can be toggled on and off
- Has a continuous (per-tick) effect
- Triggers when a mob targets you

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| dodgeNegate | 50 | add |
| learning | 4 | add |
| mastery | 4 | add |

## Related

- **Effects:** [Glorious Regen](Glorious-Regen-(TR-Nightmares))
- **Summons / entities:** Tensura
- **Referenced by:** [｢ Astraea, Lord of Gifts ｣](Astraea-Lord-of-Gifts-(TR-Nightmares)), [｢ Haniel, Lord of Glory ｣](Haniel-Lord-of-Glory-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_unique.toml`](TR-Nightmares-config-nightmare_unique).

| Option | Default | Description |
|---|---|---|
| `Glorious.mpAcquirement` | 75,000 | Magicule Acquirement Cost. |
| `Glorious.regenCostMultiplier` | 0.5 | Magicule Cost multiplier for ultraspeed regen. |
| `Glorious.dodgeChanceIgnore` | 50 | Dodge ignoring chance. |
| `Glorious.presenceSense` | 2 | Level of Presence Sense. |
| `Glorious.learningPoint` | 4 | Learning point boost for skills |
| `Glorious.masteryPoint` | 4 | Mastery point gain for Skills |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/unique-skills/glorious/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/unique-skills/glorious/)</sub>

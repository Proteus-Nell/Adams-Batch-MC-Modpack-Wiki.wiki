# Satella

<small>[TensuraMoreSkills](TensuraMoreSkills) &rsaquo; [Abilities](TensuraMoreSkills-Abilities) &rsaquo; [Unique Skills](TensuraMoreSkills-Unique-Skills)</small>

<div class="infobox">

![Satella](assets/icons/tensuramoreskills/skill/satella.png)

| | |
|---|---|
| **Type** | Unique Skill |
| **ID** | `tensuramoreskills:satella` |
| **Modes** | 2 |
| **Activation** | Toggle, Press |

</div>

> Aishteru.

## Modes

| # | Mode |
|---|---|
| 1 | Shadow Tendrils |
| 2 | Devouring Shadows |

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | `(mode == 1 ? (Integer)cfg().devouringShadowsCost.get() : (Integer)cfg().shadowTendrilsCost.get()).intValue()` |  |

## How it works

- Can be toggled on and off
- Activated by pressing the skill key
- Has a continuous (per-tick) effect
- Triggers when you are attacked
- Does something when first learned
- Does something when mastered

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| magiculeGain | gain | add |
| magiculeRegen | regen - 1 | multiply total |

## Related

- **Related skills:** [Shadow Motion](Shadow-Motion-(Tensura-Reincarnated)), [Physical Attack Nullification](Physical-Attack-Nullification-(Tensura-Reincarnated)), [Magic Darkness Transform](Magic-Darkness-Transform-(Tensura-Reincarnated)), [Darkness Attack Nullification](Darkness-Attack-Nullification-(Tensura-Reincarnated)), [Authority of Greed](Authority-of-Greed-(TensuraMoreSkills)), [True Authority of Greed](True-Authority-of-Greed-(TensuraMoreSkills)), [Witch of Envy, Satella](Witch-of-Envy-Satella-(TensuraMoreSkills)), [Darkness](Darkness-(Tensura-Reincarnated)), [Shadow Bind](Shadow-Bind-(Tensura-Reincarnated)), [Dark Cube](Dark-Cube-(Tensura-Reincarnated)), [Darkness Cannon](Darkness-Cannon-(Tensura-Reincarnated)), [True Darkness](True-Darkness-(Tensura-Reincarnated))
- **Summons / entities:** Tensura
- **Referenced by:** [Witch of Envy, Satella](Witch-of-Envy-Satella-(TensuraMoreSkills))

## In-game messages

<details><summary>Show 2 messages</summary>

- Satella copied %s
- Aishteru. The witch's love crawls through shadow and devours what touches it.

</details>

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-more-skills/abilities/unique-skills/satella/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-more-skills/abilities/unique-skills/satella/)</sub>

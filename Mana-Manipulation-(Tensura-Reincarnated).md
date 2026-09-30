# Mana Manipulation

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Mana Manipulation](assets/icons/tensura/skill/mana_manipulation.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:mana_manipulation` |
| **Activation** | Toggle |

</div>

> Grant better control on Mana with less magicule cost on casted Magics and less damage taken from magicule-based attacks.

## How it works

- Can be toggled on and off
- Has a continuous (per-tick) effect
- Triggers when you take damage

## Obtaining

- Can be learned by: [3 Tailed Fox](3-Tailed-Fox-(Ascension)), [6 Tailed Fox](6-Tailed-Fox-(Ascension)), [9 Tailed Fox](9-Tailed-Fox-(Ascension)), [Divine Kitsune](Divine-Kitsune-(Ascension)), [Kindred Bloodfiend](Kindred-Bloodfiend-(Ascension)), [Blood Noble](Blood-Noble-(Ascension)), [Elder Bloodfiend](Elder-Bloodfiend-(Ascension)), [Progenitor Bloodfiend](Progenitor-Bloodfiend-(Ascension)), [Trickster Djinn](Trickster-Djinn-(Ascension)), [Phantom Djinn](Phantom-Djinn-(Ascension)), [Royal Djinn](Royal-Djinn-(Ascension)), [Wishbound Djinn](Wishbound-Djinn-(Ascension)), [Primordial Djinn](Primordial-Djinn-(Ascension)), [Ascended Djinn](Ascended-Djinn-(Ascension)), [Sovereign Djinn](Sovereign-Djinn-(Ascension)), [Infinite Djinn](Infinite-Djinn-(Ascension)), [Omniversal Djinn](Omniversal-Djinn-(Ascension))
- Listed in the `grantedSkillIds` config option (config/tensuramoreskills-grand.toml): Skill IDs granted by Elfaria. Includes Albis so old Ars Weiss clones stay compatible, magic basics, transforms, senses, chant annulment,...
- Acquisition checks: [Molecular Manipulation](Molecular-Manipulation-(Tensura-Reincarnated)), [Magic Jamming](Magic-Jamming-(Tensura-Reincarnated))

## Related

- **Related skills:** [Molecular Manipulation](Molecular-Manipulation-(Tensura-Reincarnated)), [Magic Jamming](Magic-Jamming-(Tensura-Reincarnated))
- **Summons / entities:** Tensura
- **Referenced by:** [Law Manipulation](Law-Manipulation-(Tensura-Reincarnated))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `ManaManipulation.epAcquirement` | 200,000 | EP Requirement for Learning. |
| `ManaManipulation.magiculeDamageMultiplier` | 0.9 | The input magicule-based damage multiplier that user takes when toggled. |
| `ManaManipulation.magicCostReduction` | 0.1 | The magicule cost reduction multiplier on the user's magics when toggled. |
| `ManaManipulation.magicCostReductionMastered` | 0.2 | The magicule cost reduction multiplier on the user's magics when toggled with mastery. |

Set in [`config/tensura/ability/ability_config.toml`](Tensura-Reincarnated-config-ability_config).

| Option | Default | Description |
|---|---|---|
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |
| `Mastery.masteryPoint` | 1 | The base value of how many mastery points the player gains when using an ability - Only applies for new players when changed cus this is an attribute. |
| `Mastery.masteryHitMultiplier` | 2 | The multiplier of mastery point the player gains when the ability hit a target. |
| `Mastery.masteryKillMultiplier` | 2 | The multiplier of mastery point the player gains when the ability kills a target. |
| `Mastery.masteryHoldTick` | 60 | How long in tick the user need to hold down an ability to gain a mastery point for holding abilities. |
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |

## Tags

`tensura:skills/extra_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/mana-manipulation/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/mana-manipulation/)</sub>

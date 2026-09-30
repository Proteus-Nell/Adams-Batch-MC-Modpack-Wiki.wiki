# Commander

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Unique Skills](Tensura-Reincarnated-Unique-Skills)</small>

<div class="infobox">

![Commander](assets/icons/tensura/skill/commander.png)

| | |
|---|---|
| **Type** | Unique Skill |
| **ID** | `tensura:commander` |
| **Modes** | 3 |
| **Acquisition cost (MP)** | 30,000 |
| **Activation** | Toggle, Press |

</div>

> Lead the charge with your allies. Empower yourself and your allies to give yourself an overwhelming advantage.

## Modes

| # | Mode |
|---|---|
| 1 | Communication: Movement |
| 2 | Communication: Targeting |
| 3 | Thought Domination |

## How it works

- Can be toggled on and off
- Activated by pressing the skill key
- Has a continuous (per-tick) effect

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| degrade | 1 | add |
| melee | 10 | add |
| projectile | 10 | add |
| negate | 50 | add |

## Obtaining

- Listed in the `startingSkills` config option (config/tensura/reincarnation_config.toml): List of Unique skills that can be randomly obtained through reincarnation.
- Listed in the `secondSkills` config option (config/tensura/reincarnation_config.toml): List of Unique skills that can be randomly obtained through reincarnation as a second Unique - Only applies when the Skill Number on...
- Listed in the `uniqueSkills` config option (config/tensura/ability/skill/unique_config.toml): List of Unique skills that can be created by Creator.

## Related

- **Effects:** [Inspiration](Inspiration-(Tensura-Reincarnated))
- **Summons / entities:** Tensura
- **Referenced by:** [Alteration](Alteration-(TR-Nightmares)), [｢ Amaterasu, Lord of Shimmering Flames ｣](Amaterasu-Lord-of-Shimmering-Flames-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/unique_config.toml`](Tensura-Reincarnated-config-unique_config).

| Option | Default | Description |
|---|---|---|
| `Commander.mpAcquirement` | 30,000 | Magicule Acquirement Cost. |
| `Commander.chantSpeed` | 2 | The chant speed multiplier when toggled. |
| `Commander.meleeDodge` | 10 | Melee Dodge Chance when toggled. |
| `Commander.projectileDodge` | 10 | Projectile Dodge Chance when toggled. |
| `Commander.dodgeNegation` | 50 | Dodge Negation Chance when toggled. |
| `Commander.inspireRadius` | 30 | The radius in block for Inspire Force's effect on allies. |
| `Commander.inspireMultiplier` | 0.3 | The multiplier of boost on each physical stats of allies when applied with Inspire Force (doubled with mastery). |
| `Commander.inspireCritChance` | 30 | The Critical Attack Chance for allies when applied with Inspire Force (doubled with mastery). |

## Tags

`tensura:skills/unique_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/unique-skills/commander/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/unique-skills/commander/)</sub>

# Scholar

<small>[Tensura: Mysticism](Tensura-Mysticism) &rsaquo; [Abilities](Tensura-Mysticism-Abilities) &rsaquo; [Unique Skills](Tensura-Mysticism-Unique-Skills)</small>

<div class="infobox">

![Scholar](assets/icons/mysticism/skill/scholar.png)

| | |
|---|---|
| **Type** | Unique Skill |
| **ID** | `mysticism:scholar` |
| **Activation** | Toggle, Press |

</div>

> Learn and master skills quicker. Study your targets when they attack. Learn enchantments and apply them to weaponry.

## How it works

- Can be toggled on and off
- Activated by pressing the skill key
- Triggers when you are attacked
- Does something when first learned

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| learning | 6 | add |
| mastery | 6 | add |

## Related

- **Summons / entities:** Tensura

## Stats (config defaults)

Set in [`config/mysticism/ability/skill/unique_config.toml`](Tensura-Mysticism-config-unique_config).

| Option | Default | Description |
|---|---|---|
| `Scholar.mpAcquirement` | 35,000 | Magicule Acquirement Cost. |
| `Scholar.learningPoint` | 6 | The bonus number of learning point to gain when toggled. |
| `Scholar.masteryPoint` | 6 | The bonus number of mastery point to gain when toggled. |
| `Scholar.studyChance` | 20 | The chance to study the opponent when they attack you. |
| `Scholar.studyDodgeBase` | 0 | The base dodge chance without studying the opponent. |
| `Scholar.studyDodgePerPoint` | 1 | The study points that translate into dodge chance you gain towards that entity type whenever you successfully study them. |
| `Scholar.studyDodgePlayerMax` | 50 | The maximum amount of dodge chance you can gain against players. |
| `Scholar.studyDodgePlayerMaxMastered` | 70 | The maximum amount of dodge chance you can gain against players when the skill is mastered. |
| `Scholar.studyDodgeEntityMax` | 75 | The maximum amount of dodge chance you can gain against a specific entity type. |
| `Scholar.studyDodgeEntityMaxMastered` | 100 | The maximum amount of dodge chance you can gain against a specific entity type when the skill is mastered. |
| `Scholar.enchantmentBlacklist` | - | Lists of enchantments that Scholar cannot learn or enchant. |
| `Scholar.maxBonusBlacklist` | - | Lists of enchantments that Scholar cannot learn or enchant above the enchantment's maximum level. |
| `Scholar.maxBonusLevel` | 5 | The maximum bonus of level that the player can increase. |

## In-game messages

<details><summary>Show 4 messages</summary>

- You could not raise the book's level! Needs %s experience levels.
- By lowering the level of [%s] you have received %s experience levels.
- Enchantment [%s]'s level was raised! Consumed %s experience levels.
- Gained a study point for %s!

</details>

## Tags

`tensura:skills/unique_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-mysticism/abilities/unique-skills/scholar/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-mysticism/abilities/unique-skills/scholar/)</sub>

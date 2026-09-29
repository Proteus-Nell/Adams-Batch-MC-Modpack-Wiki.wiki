# Tempter

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Unique Skills](TR-Nightmares-Unique-Skills)</small>

<div class="infobox">

| | |
|---|---|
| **Type** | Unique Skill |
| **ID** | `trnightmare:tempter` |
| **Modes** | 5 |
| **Acquisition cost (MP)** | 90,000 |
| **Max mastery** | 15,000 |
| **Cooldowns (s)** | 1,200, 500, 15 |
| **Activation** | Press |

</div>

> Unique temptation — Charm, Temptation World, Reality Exchange, Solicitation, and End of World.

## Modes

| # | Mode |
|---|---|
| 1 | Charm |
| 2 | Temptation World |
| 3 | Reality Exchange |
| 4 | Solicitation |
| 5 | End of World |

## How it works

- Activated by pressing the skill key
- Triggers when you are attacked

## Obtaining

- Listed in the `astralExtraUniqueSkills` config option (config/nightmare/ability/skill/nightmare_ult.toml): Extra unique skill IDs merged into Astral Light Skill Creation (after Tensura Creator).
- Listed in the `skillTheftBlacklist` config option (config/nightmare/ability/skill/nightmare_ult.toml): Skill IDs that Mammon cannot copy or steal.

## Related

- **Referenced by:** [Alteration](Alteration-(TR-Nightmares)), [｢ Azazel, Lord of Temptation ｣](Azazel-Lord-of-Temptation-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_unique.toml`](TR-Nightmares-config-nightmare_unique).

| Option | Default | Description |
|---|---|---|
| `Tempter.mpAcquirement` | 90,000 |  |
| `Tempter.seekerMasteredSkills` | 50 |  |
| `Tempter.tempterMasteredSpells` | 50 |  |
| `Tempter.solicitationLearnPoints` | 300 |  |
| `Tempter.endOfWorldLearnPoints` | 500 |  |
| `Tempter.copyChance` | 35 |  |
| `Tempter.copyChanceMastered` | 75 |  |
| `Tempter.copyCooldown` | 15 |  |

Set in [`config/nightmare/ability/skill/nightmare_ult.toml`](TR-Nightmares-config-nightmare_ult).

| Option | Default | Description |
|---|---|---|
| `ultMasteryConfig.masterySinUlt` | 15,000 | The max amount of mastery points for Sin Ultimate Skills. |
| `ultMasteryConfig.masterySinUlt` | 15,000 | The max amount of mastery points for Sin Ultimate Skills. |
| `ultMasteryConfig.masteryVirtueUlt` | 25,000 | The max amount of mastery points for Virtue Ultimate Skills. |
| `ultMasteryConfig.masteryAngelicUlt` | 5,000 | The max amount of mastery points for Angelic Ultimate Skills. |
| `ultMasteryConfig.masteryDemonicUlt` | 5,000 | The max amount of mastery points for Demonic Ultimate Skills. |
| `ultMasteryConfig.masteryGodUlt` | 50,000 | The max amount of mastery points for God Ultimate Skills. |
| `ultMasteryConfig.masteryKingUlt` | 35,000 | The max amount of mastery points for King Ultimate Skills. |
| `ultMasteryConfig.masteryGenericUlt` | 5,000 | The max amount of mastery points for Generic Ultimate Skills. |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/unique-skills/tempter/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/unique-skills/tempter/)</sub>

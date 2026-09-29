# ｢ Lucifer, Lord of Pride ｣

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Ultimate Skills](TR-Nightmares-Ultimate-Skills)</small>

<div class="infobox">

![｢ Lucifer, Lord of Pride ｣](assets/icons/trnightmare/skill/lucifer.png)

| | |
|---|---|
| **Type** | Ultimate Skill |
| **ID** | `trnightmare:lucifer` |
| **Modes** | 6 |
| **Acquisition cost (MP)** | 1,700,000 |
| **Max mastery** | 15,000 |
| **Cooldowns (s)** | max((4.5 × mastery), 1) |
| **Activation** | Press, Hold |

</div>

> Lucifer, Lord Of Pride is capable of perfectly anything, with the ability of any skill that the user is able to see and then analyze. This is known as Perfect Reproduction however further more, the Ultimate Skill Lucifer, Lord Of Pride is capable of so much more...

## Modes

| # | Mode |
|---|---|
| 1 | Mass Analysis |
| 2 | Total Analysis |
| 3 | Perfect Reproduction |
| 4 | Happy Birthday! |
| 5 | Perfect Optimization |
| 6 | Countermeasure |

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | *set by config (base cost (ego ultimate cost))* |  |
| Always | var14 (ego ultimate cost) |  |

## How it works

- Activated by pressing the skill key
- Charged or channelled by holding the skill key
- Triggers when the held key is released
- Adjusted by scrolling while active
- Has a continuous (per-tick) effect
- Triggers when you damage a target
- Triggers on melee contact
- Triggers when you are attacked
- Triggers when you take damage
- Triggers when an effect is applied to you
- Triggers when a projectile hits you
- Triggers when you die
- Triggers when you respawn
- Does something when first learned

## Obtaining

- Lucifer, Lord Of Pride has evolved from Pride
- Listed in the `skillEngraveBlacklist` config option (config/nightmare/ability/skill/nightmare_ult.toml): Skills that cannot be engraved through Amatsumara skill engrave.
- Listed in the `AngelicSkillsList` config option (serverconfig/nightmare/mechanic/nightmare_mechanics.toml): List of Angelic skills registry names that can be created via Holy Essence consumption. Format: modid:skill_name
- Acquisition checks: [Pride](Pride-(Tensura-Reincarnated)), [｢ Lucifer, Lord of Pride ｣](Lucifer-Lord-of-Pride-(TR-Nightmares))
- In-game message: *The Unique Skill Pride has evolved into the Ultimate Skill. Lucifer, Lord of Pride.*

## Related

- **Related skills:** [Pride](Pride-(Tensura-Reincarnated)), [Infinity Prison](Infinity-Prison-(Tensura-Reincarnated))
- **Effects:** [Godspeed Regeneration](Godspeed-Regeneration-(TR-Nightmares))
- **Referenced by:** [Ultimate Arroganz](Ultimate-Arroganz-(TR-Nightmares)), [｢ Nodens, God of Abyss ｣](Nodens-God-of-Abyss-(TR-Nightmares)), [Pride Manas](Pride-Manas-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_ult.toml`](TR-Nightmares-config-nightmare_ult).

| Option | Default | Description |
|---|---|---|
| `Lucifer.masterySinUlt` | 15,000 | The max amount of mastery points for Sin Ultimate Skills. |
| `Lucifer.masteryVirtueUlt` | 25,000 | The max amount of mastery points for Virtue Ultimate Skills. |
| `Lucifer.masteryAngelicUlt` | 5,000 | The max amount of mastery points for Angelic Ultimate Skills. |
| `Lucifer.masteryDemonicUlt` | 5,000 | The max amount of mastery points for Demonic Ultimate Skills. |
| `Lucifer.masteryGodUlt` | 50,000 | The max amount of mastery points for God Ultimate Skills. |
| `Lucifer.masteryKingUlt` | 35,000 | The max amount of mastery points for King Ultimate Skills. |
| `Lucifer.masteryGenericUlt` | 5,000 | The max amount of mastery points for Generic Ultimate Skills. |
| `Lucifer.mpAcquirement` | 1,700,000 | The Cost for the Ultimate Skill: Lucifer. |
| `Lucifer.copyChance` | 20 | The skill copy chance when attacked (Arroganz). Matches Tensura Pride defaults. |
| `Lucifer.copyChanceMastered` | 100 | The skill copy chance when attacked with mastery. |
| `Lucifer.copyMastery` | 0.0004 | Mastery gained per magicule cost of a successfully copied ability. |
| `Lucifer.copyMasteryFail` | 0 | Multiplier of mastery gained per magicule cost of a failed copy attempt. |
| `Lucifer.copyCooldown` | 45 | Cooldown in seconds per mastery gained from a successful copy. |
| `Lucifer.copyCooldownFail` | 4.5 | Cooldown in seconds per mastery gained from a failed copy. |
| `Lucifer.ocularAnalysisCooldown` | 0 | Cooldown ticks applied to Ocular Analysis (mode 1) after attempts. Arroganz uses copyCooldown \* mastery on slot 0. |
| `Lucifer.LuciferMastered` | 100 | Number of mastered skills required for Lucifer evolution. |
| `Lucifer.LuciferHPPercentage` | 0.4 | HP percentage threshold for Lucifer evolution. |
| `Lucifer.enableUltimateEvolution` | true | Whether Lucifer evolution is allowed. If false, Pride cannot evolve into Lucifer. |
| `Lucifer.copyRanged` | 25 | This is the range of the projectile copying of Lucifer. |
| `Lucifer.copyRange` | 5 | This is the range of the normal copying of Lucifer. |

## Tags

`tensura:skills/ultimate_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/ultimate-skills/lucifer/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/ultimate-skills/lucifer/)</sub>

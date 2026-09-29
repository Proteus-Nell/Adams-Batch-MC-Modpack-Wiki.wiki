# ｢ Raguel, Lord of Charity ｣

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Ultimate Skills](TR-Nightmares-Ultimate-Skills)</small>

<div class="infobox">

| | |
|---|---|
| **Type** | Ultimate Skill |
| **ID** | `trnightmare:raguel` |
| **Modes** | 2 |
| **Acquisition cost (MP)** | 900,000 |
| **Max mastery** | 3,000 |
| **Cooldowns (s)** | 5 |
| **Activation** | Toggle, Press, Hold |

</div>

> Ultimate charity — upgraded Encore and Stockpile, Parallel Existence, optional Cardinal Acceleration, and Amplification with Thought Acceleration (non-stacking).

## Modes

| # | Mode |
|---|---|
| 1 | Parallel Existence |
| 2 | Cardinal Acceleration |

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | *set by config (base cost (ego ultimate cost))* |  |

## How it works

- Can be toggled on and off
- Activated by pressing the skill key
- Charged or channelled by holding the skill key
- Triggers when the held key is released
- Has a continuous (per-tick) effect
- Triggers when you damage a target

## Obtaining

- Listed in the `virtueDominionSkills` config option (config/nightmare/ability/skill/nightmare_ult.toml): Virtue skills that Ultimate Dominion can copy from targets.
- Listed in the `skillEngraveBlacklist` config option (config/nightmare/ability/skill/nightmare_ult.toml): Skills that cannot be engraved through Amatsumara skill engrave.
- Acquisition checks: [｢ Raguel, Lord of Charity ｣](Raguel-Lord-of-Charity-(TR-Nightmares)), [Endorse](Endorse-(TR-Nightmares))
- In-game message: *You have awakened Raguel, Lord of Charity.*

## Related

- **Related skills:** [Endorse](Endorse-(TR-Nightmares))
- **Effects:** [Acceleration](Acceleration-(TR-Nightmares))
- **Summons / entities:** Melting Heated Beam
- **Referenced by:** [｢ Agni, Lord of Blaze ｣](Agni-Lord-of-Blaze-(TR-Nightmares)), [｢ Cthugha, King of Divine Flame ｣](Cthugha-King-of-Divine-Flame-(TR-Nightmares)), [Pride Manas](Pride-Manas-(TR-Nightmares)), [Joyful Manas](Joyful-Manas-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_ult.toml`](TR-Nightmares-config-nightmare_ult).

| Option | Default | Description |
|---|---|---|
| `Raguel.masterySinUlt` | 15,000 | The max amount of mastery points for Sin Ultimate Skills. |
| `Raguel.masteryVirtueUlt` | 25,000 | The max amount of mastery points for Virtue Ultimate Skills. |
| `Raguel.masteryAngelicUlt` | 5,000 | The max amount of mastery points for Angelic Ultimate Skills. |
| `Raguel.masteryDemonicUlt` | 5,000 | The max amount of mastery points for Demonic Ultimate Skills. |
| `Raguel.masteryGodUlt` | 50,000 | The max amount of mastery points for God Ultimate Skills. |
| `Raguel.masteryKingUlt` | 35,000 | The max amount of mastery points for King Ultimate Skills. |
| `Raguel.masteryGenericUlt` | 5,000 | The max amount of mastery points for Generic Ultimate Skills. |
| `Raguel.mpAcquirement` | 900,000 | Magicule obtainment cost. |
| `Raguel.maxMastery` | 3,000 | Max mastery. |
| `Raguel.parallelMaxClones` | 3 | Parallel mode max clones. |
| `Raguel.parallelCooldownSeconds` | 5 | Parallel mode cooldown (Tensura seconds). |
| `Raguel.cardinalDashSpeed` | 1.6 | Cardinal dash speed (not mastered). |
| `Raguel.cardinalDashSpeedMastered` | 2.2 | Cardinal dash speed (mastered). |
| `Raguel.cardinalCooldownSeconds` | 5 | Cardinal mode cooldown after release (Tensura seconds). |
| `Raguel.cardinalMasteryTickInterval` | 20 | Cardinal mastery tick interval while channeling (ticks). |
| `Raguel.cardinalBeamFlameDamage` | 250 | Cardinal beam flame damage (not mastered). |
| `Raguel.cardinalBeamFlameDamageMastered` | 350 | Cardinal beam flame damage (mastered). |
| `Raguel.cardinalBeamEnergyCost` | 50 | Cardinal beam energy cost per tick pair second value. |
| `Raguel.cardinalBeamThickness` | 0.5 | Cardinal beam thickness. |
| `Raguel.cardinalBeamDurationTicks` | 21 | Cardinal beam duration ticks. |
| `Raguel.cardinalBeamRange` | 105 | Cardinal beam range. |
| `Raguel.cardinalBeamInaccuracy` | 0 | Cardinal beam inaccuracy. |
| `Raguel.cardinalDashFlameDamage` | 350 | Cardinal dash bonus flame damage (not mastered). |
| `Raguel.cardinalDashFlameDamageMastered` | 500 | Cardinal dash bonus flame damage (mastered). |
| `Raguel.cardinalDashHitboxRadius` | 2.5 | Cardinal dash hitbox inflate radius. |
| `Raguel.cardinalMoveSpeedBaseline` | 0.1 | Movement speed baseline used for cardinal speed scaling. |
| `Raguel.cardinalSpeedBonusPerTenth` | 0.2 | Cardinal speed scaling bonus per tenth over baseline. |
| `Raguel.evolutionRaidWins` | 25 | Raid wins required to evolve Endorse into Raguel. |
| `Raguel.evolutionCuredZombieVillagers` | 1 | Cured zombie villagers required to evolve Endorse into Raguel. |
| `Raguel.enableUltimateEvolution` | true | Whether Raguel evolution is allowed. |

Set in [`config/nightmare/ability/skill/nightmare_unique.toml`](TR-Nightmares-config-nightmare_unique).

| Option | Default | Description |
|---|---|---|
| `endorse.mpAcquirement` | 90,000 | Magicule obtainment cost. |
| `endorse.mpAcquirement` | 90,000 | Magicule obtainment cost. |
| `endorse.maxMastery` | 1,000 | Max mastery. |
| `endorse.stockpileCooldownSeconds` | 5 | Stockpile mode cooldown (Tensura seconds). |

## Tags

`tensura:skills/joyful`, `tensura:skills/ultimate_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/ultimate-skills/raguel/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/ultimate-skills/raguel/)</sub>

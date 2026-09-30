# Time Traveler

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Unique Skills](TR-Nightmares-Unique-Skills)</small>

<div class="infobox">

| | |
|---|---|
| **Type** | Unique Skill |
| **ID** | `trnightmare:time_traveler` |
| **Modes** | 3 |
| **Acquisition cost (MP)** | 65,000 |
| **Max mastery** | 1,000 |
| **Cooldowns (s)** | 300, 600 |
| **Activation** | Press |

</div>

> Bend causality — auto-save your state, cheat death, and rewind the battlefield.

## Modes

| # | Mode |
|---|---|
| 1 | Time Leap |
| 2 | Further Fate |
| 3 | Reverse Fate |

## How it works

- Activated by pressing the skill key
- Has a continuous (per-tick) effect
- Triggers when you die

## Obtaining

- Listed in the `blacklistedIds` config option (config/nightmare/ability/skill/nightmare_extra.toml): Skill ids that are banned from being transferred through Food Chain.

## Related

- **Related skills:** [Usurper](Usurper-(Tensura-Reincarnated)), [Infinity Prison](Infinity-Prison-(Tensura-Reincarnated)), [Absolute Severance](Absolute-Severance-(Tensura-Reincarnated))
- **Summons / entities:** [Hinata Sakaguchi](Hinata-Sakaguchi-(Tensura-Reincarnated)), [Sentient Boss Masayuuki](Sentient-Boss-Masayuuki-(TR-Nightmares))
- **Referenced by:** [Witch's Greed](Witch's-Greed-(TR-Nightmares)), [｢ Yog-Sothoth, Lord of Space-Time ｣](Yog-Sothoth-Lord-of-Space-Time-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_unique.toml`](TR-Nightmares-config-nightmare_unique).

| Option | Default | Description |
|---|---|---|
| `timeTraveler.epAcquirement` | 65,000 | EP / magicule obtainment cost. |
| `timeTraveler.learningCost` | 1,500 | Learning / mastery point cost. |
| `timeTraveler.maxMastery` | 1,000 | Max mastery. |
| `timeTraveler.timeLeapCooldownSeconds` | 600 | Time Leap: cooldown between automatic saves (Tensura seconds). |
| `timeTraveler.deathHealHpFraction` | 0.1 | Time Leap: fraction of max HP restored on death rewind. |
| `timeTraveler.reverseFateLearnPoints` | 500 | Reverse Fate: learn points required. |
| `timeTraveler.reverseFateRadius` | 60 | Reverse Fate: snapshot radius in blocks. |
| `timeTraveler.reverseFateCooldownSeconds` | 300 | Reverse Fate: cooldown after rewind (Tensura seconds). |

## In-game messages

<details><summary>Show 9 messages</summary>

- Time Leap
- Further Fate
- Reverse Fate
- Time Leap — returned to your last save.
- Reverse Fate anchored %s entities.
- Reverse Fate rewound %s entities.
- Reverse Fate requires mastery.
- Reverse Fate must be learned first.
- Further Fate granted %s

</details>

## Tags

`tensura:skills/no_plundering`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/unique-skills/time-traveler/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/unique-skills/time-traveler/)</sub>

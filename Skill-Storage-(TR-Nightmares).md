# Skill Storage

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Extra Skills](TR-Nightmares-Extra-Skills)</small>

<div class="infobox">

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `trnightmare:skill_storage` |
| **Modes** | 3 |
| **Activation** | Press |

</div>

> View and manage your learned skills; destroy to unlearn and store for later recreation.

## Modes

| # | Mode |
|---|---|
| 1 | Skill Creation |
| 2 | Skill Update |
| 3 | Skill Duplication |

## How it works

- Activated by pressing the skill key
- Does something when first learned

## Obtaining

- Listed in the `blacklistedIds` config option (config/nightmare/ability/skill/nightmare_extra.toml): Skill ids that are banned from being transferred through Food Chain.

## Related

- **Referenced by:** [｢ Shub-Niggurath, King of Harvest ｣](Shub-Niggurath-King-of-Harvest-(TR-Nightmares)), [｢ Nodens, God of Abyss ｣](Nodens-God-of-Abyss-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_extra.toml`](TR-Nightmares-config-nightmare_extra).

| Option | Default | Description |
|---|---|---|
| `SkillStorage.excludedSkillIds` | "trnightmare:shub-niggurath", "trnightmare:nodens", "trnightmare:ultimate_arroganz" | Skill ids that Skill Storage will NOT store when obtained (blacklist). |
| `SkillStorage.allowedSkillIds` | [] (empty) | Skill ids that are allowed to be stored (empty = allow all not in exclusion list). |

## In-game messages

<details><summary>Show 1 messages</summary>

- Update Stored Mastery

</details>

## Tags

`tensura:skills/no_plundering`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/extra-skills/skill-storage/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/extra-skills/skill-storage/)</sub>

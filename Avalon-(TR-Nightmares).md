# Avalon

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Intrinsic Skills](TR-Nightmares-Intrinsic-Skills)</small>

<div class="infobox">

![Avalon](assets/icons/trnightmare/skill/avalon.png)

| | |
|---|---|
| **Type** | Intrinsic Skill |
| **ID** | `trnightmare:avalon` |
| **Activation** | Toggle |

</div>

> Blessed by the Fae, you often avoid getting hit by attacks

## How it works

- Can be toggled on and off
- Triggers when you are attacked

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| melee | 50 | add |
| projectile | 50 | add |

## Obtaining

- Listed in the `intrinsicSkills` config option (config/nightmare/race/scholar_config.toml): List of skills obtained by this race.
- Listed in the `allowedSkills` config option (config/nightmare/ability/skill/nightmare_unique.toml): List of skills Handler is allowed to upgrade. (is every skill it can by default)

## Related

- **Summons / entities:** Tensura

## Stats (config defaults)

Set in [`config/nightmare/ability/skill/nightmare_intrinsic.toml`](TR-Nightmares-config-nightmare_intrinsic).

| Option | Default | Description |
|---|---|---|
| `Avalon.mpAcquirement` | 10,000 | Magicule Acquirement Cost. |
| `Avalon.dodgeChance` | 50 | Dodge chance for Non-Magical attacks out of 100. |
| `Avalon.projectileChance` | 50 | Dodge chance for Projectile attacks out of 100. |

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/intrinsic-skills/avalon/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/intrinsic-skills/avalon/)</sub>

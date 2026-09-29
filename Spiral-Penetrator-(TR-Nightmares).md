# Spiral Penetrator

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Battlewill](TR-Nightmares-Battlewill)</small>

<div class="infobox">

| | |
|---|---|
| **Type** | Battlewill |
| **ID** | `trnightmare:spiral_penetrator` |
| **Cooldowns (s)** | 300 |
| **Activation** | Press, Hold |

</div>

> Charge up power scales, then lunge through your target with a piercing strike.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always |  | 25,000 |

## How it works

- Activated by pressing the skill key
- Charged or channelled by holding the skill key
- Triggers when the held key is released

## Stats (config defaults)

Set in [`config/nightmare/ability/battlewill/nightmare_battlewill.toml`](TR-Nightmares-config-nightmare_battlewill).

| Option | Default | Description |
|---|---|---|
| `SpiralPenetrator.epAcquirement` | 750,000 | EP required to learn Spiral Penetrator. (unused) |
| `SpiralPenetrator.learningAuraCost` | 25,000 | Aura point cost used while learning Spiral Penetrator. |
| `SpiralPenetrator.auraCostPerPowerScale` | 25,000 | Aura cost per power scale. |
| `SpiralPenetrator.chargeStepTicks` | 10 | Ticks needed to gain one power scale. |
| `SpiralPenetrator.maxPowerScale` | 10 | Maximum power scale. |
| `SpiralPenetrator.damageMultiplierPerPowerScale` | 15 | Damage multiplier per power scale. |
| `SpiralPenetrator.cooldownSeconds` | 300 | Cooldown in seconds after firing. |

## In-game messages

<details><summary>Show 1 messages</summary>

- Spiral Penetrator  ▶  Charge: %1$s / %2$s  (%3$s dmg)

</details>

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/battlewill/spiral-penetrator/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/battlewill/spiral-penetrator/)</sub>

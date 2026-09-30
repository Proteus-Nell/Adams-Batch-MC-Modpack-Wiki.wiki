# Battle Mode

<small>[TR: Nightmares](TR-Nightmares) &rsaquo; [Abilities](TR-Nightmares-Abilities) &rsaquo; [Battlewill](TR-Nightmares-Battlewill)</small>

<div class="infobox">

| | |
|---|---|
| **Type** | Battlewill |
| **ID** | `trnightmare:battle_mode` |
| **Cooldowns (s)** | 3 |
| **Activation** | Press |

</div>

> Lock onto the target in your sights. The lock breaks if they move too far, out-conceal your Presence Sense, or you release it.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always |  | 10,000 or 500 |

## How it works

- Activated by pressing the skill key
- Has a continuous (per-tick) effect

## Related

- **Effects:** [Presence Sense](Presence-Sense-(Tensura-Reincarnated)), [Presence Concealment](Presence-Concealment-(Tensura-Reincarnated)), [Complete Concealment](Complete-Concealment-(TR-Nightmares))
- **Summons / entities:** Tensura

## Stats (config defaults)

Set in [`config/nightmare/ability/battlewill/nightmare_battlewill.toml`](TR-Nightmares-config-nightmare_battlewill).

| Option | Default | Description |
|---|---|---|
| `BattleMode.epAcquirement` | 750,000 | EP required to learn Battle Mode. (unused) |
| `BattleMode.learningAuraCost` | 10,000 | Aura point cost used while learning Battle Mode. |
| `BattleMode.auraCostPerSecond` | 500 | Aura cost per second while locked on. |
| `BattleMode.lockRange` | 128 | Maximum lock range in blocks. |
| `BattleMode.cooldownSeconds` | 3 | Cooldown in seconds after locking or unlocking. |

## In-game messages

<details><summary>Show 3 messages</summary>

- Lock On — %1$s
- Locked onto %1$s
- Lock released

</details>

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/battlewill/battle-mode/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tr-nightmares/abilities/battlewill/battle-mode/)</sub>

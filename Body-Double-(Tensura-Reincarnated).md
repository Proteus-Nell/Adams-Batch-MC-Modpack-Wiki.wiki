# Body Double

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Body Double](assets/icons/tensura/skill/body_double.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:body_double` |
| **Modes** | 2 |
| **Cooldowns (s)** | 1 mastered, 3 otherwise |
| **Activation** | Press |

</div>

> Use a tenth of your magical power to summon an identical clone which takes increased damage but will fight for you until the end. The user can exchange places with the clone but risk taking increased damage.

## Modes

| # | Mode |
|---|---|
| 1 | Clone Creation |
| 2 | Clone Control |

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | base max MP × 0.1 ÷ 5 |  |

## How it works

- Activated by pressing the skill key
- Has a continuous (per-tick) effect
- Triggers when you die
- Triggers when you respawn
- Triggers when one of your subordinates dies

## Obtaining

- Can be learned by: [Cursed Dreadnaught](Cursed-Dreadnaught-(Ascension)), [Phantom Corsair](Phantom-Corsair-(Ascension)), [Davy Jones](Davy-Jones-(Ascension))
- Innate to mobs: [Ifrit](Ifrit-(Tensura-Reincarnated-mob))
- Acquisition checks: [Doppelganger](Doppelganger-(Tensura-Reincarnated))

## Related

- **Related skills:** [Doppelganger](Doppelganger-(Tensura-Reincarnated))
- **Effects:** [Fragility](Fragility-(Tensura-Reincarnated)), [Energy Blockade](Energy-Blockade-(Tensura-Reincarnated))
- **Summons / entities:** Boss Killed, [Ifrit](Ifrit-(Tensura-Reincarnated-mob)), Tensura, [Clone](Clone-(Tensura-Reincarnated))
- **Referenced by:** [Hive King](Hive-King-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `BodyDouble.epAcquirement` | 100,000 | EP Requirement for Learning. |
| `BodyDouble.cloneEP` | 0.1 | The EP multiplier of the user's maximum Magicule that a body double will have. |
| `BodyDouble.originalBodyRadius` | 50 | The radius in block that the user needs to stay near the Original Body when controlling a clone. |
| `BodyDouble.originalBodyDamage` | 0.1 | The multiplier of max health and spiritual health that the use loses every 5 second when controlling a clone too far away from the Original Body. |
| `BodyDouble.cloneHeal` | 2 | The amount of HP that a clone heals each second. |
| `BodyDouble.cloneHealEnergy` | 20 | The amount of Energy that a clone uses each second when healing. |
| `BodyDouble.cloneFragility` | 2 | The level of Fragility to given to a clone or the user has when controlling a clone. |
| `BodyDouble.cooldown` | 3 | The cooldown in second to spawn a clone. |
| `BodyDouble.cooldownMastered` | 1 | The cooldown in second to spawn a clone when mastered. |

## Tags

`tensura:skills/extra_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/body-double/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/body-double/)</sub>

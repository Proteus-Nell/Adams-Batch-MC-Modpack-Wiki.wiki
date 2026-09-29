# Infinite Regeneration

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Infinite Regeneration](assets/icons/tensura/skill/infinite_regeneration.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:infinite_regeneration` |
| **Activation** | Toggle |

</div>

> Use your massive amount of magicule to instantly regenerate from all but the most grievous of injuries.

## How it works

- Can be toggled on and off
- Has a continuous (per-tick) effect

## Obtaining

- Intrinsic skill of: [Demon Slime](Demon-Slime-(Tensura-Reincarnated)), [God Slime](God-Slime-(Tensura-Reincarnated)), [Divine Vampire](Divine-Vampire-(Tensura-Reincarnated)), [High-Class Demon](High-Class-Demon-(TR-Nightmares))
- Can be learned by: [Divine Angel](Divine-Angel-(Ascension)), [Fallen Angel](Fallen-Angel-(Ascension)), [Cosmic Deity](Cosmic-Deity-(Ascension)), [Chaotic Deity](Chaotic-Deity-(Ascension)), [Frog Monarch](Frog-Monarch-(Ascension)), [9 Tailed Fox](9-Tailed-Fox-(Ascension)), [Divine Kitsune](Divine-Kitsune-(Ascension)), [Progenitor Bloodfiend](Progenitor-Bloodfiend-(Ascension)), [Ascended Djinn](Ascended-Djinn-(Ascension)), [Sovereign Djinn](Sovereign-Djinn-(Ascension)), [Infinite Djinn](Infinite-Djinn-(Ascension)), [Omniversal Djinn](Omniversal-Djinn-(Ascension)), [Chaos Dragon](Chaos-Dragon-(Ascension)), [Death Tyrant](Death-Tyrant-(Ascension)), [Sun Wukong](Sun-Wukong-(Ascension))
- Listed in the `intrinsicPool` config option (config/nightmare/race/chimera_config.toml): List of intrinsic skills Divine Chimera can randomly receive.
- Listed in the `intrinsicPool` config option (config/nightmare/race/demon_clan_config.toml): Intrinsic pool (if used).
- Listed in the `intrinsicSkills` config option (config/mysticism/race/wyrm_config.toml): The list of intrinsic skills that the race gets.
- Acquisition checks: [Ultraspeed Regeneration](Ultraspeed-Regeneration-(Tensura-Reincarnated))

## Related

- **Related skills:** [Ultraspeed Regeneration](Ultraspeed-Regeneration-(Tensura-Reincarnated))
- **Effects:** [Instant Regeneration](Instant-Regeneration-(Tensura-Reincarnated))
- **Referenced by:** [Imaginator](Imaginator-(TR-Nightmares)), [Arelkos](Arelkos-(TR-Nightmares)), [Dragon Factor Haki](Dragon-Factor-Haki-(TR-Nightmares)), [Tenacity](Tenacity-(Tensura-Mysticism)), [Butcher](Butcher-(Tensura-Mysticism)), [Timeless Mage](Timeless-Mage-(Ascension))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `InfiniteRegeneration.epAcquirement` | 2,000,000 | EP Requirement for Learning. |
| `InfiniteRegeneration.magiculeCost` | 100 | Magicule Cost per HP regenerated. |
| `InfiniteRegeneration.magiculeCostMastered` | 60 | Magicule Cost per HP regenerated when mastered. |
| `InfiniteRegeneration.shpMagiculeCost` | 120 | Magicule Cost per SHP regenerated. |
| `InfiniteRegeneration.shpMagiculeCostMastered` | 80 | Magicule Cost per SHP regenerated when mastered. |

Set in [`config/tensura/ability/ability_config.toml`](Tensura-Reincarnated-config-ability_config).

| Option | Default | Description |
|---|---|---|
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |
| `Mastery.masteryPoint` | 1 | The base value of how many mastery points the player gains when using an ability - Only applies for new players when changed cus this is an attribute. |
| `Mastery.masteryHitMultiplier` | 2 | The multiplier of mastery point the player gains when the ability hit a target. |
| `Mastery.masteryKillMultiplier` | 2 | The multiplier of mastery point the player gains when the ability kills a target. |
| `Mastery.masteryHoldTick` | 60 | How long in tick the user need to hold down an ability to gain a mastery point for holding abilities. |
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |

## Tags

`tensura:skills/extra_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/infinite-regeneration/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/infinite-regeneration/)</sub>

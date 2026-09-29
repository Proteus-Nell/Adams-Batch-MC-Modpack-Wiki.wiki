# Flame Breath

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Intrinsic Skills](Tensura-Reincarnated-Intrinsic-Skills)</small>

<div class="infobox">

![Flame Breath](assets/icons/tensura/skill/flame_breath.png)

| | |
|---|---|
| **Type** | Intrinsic Skill |
| **ID** | `tensura:flame_breath` |
| **Activation** | Press, Hold |

</div>

> Spew fire to burn away enemies and set fire to the land.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | 30 |  |

## How it works

- Activated by pressing the skill key
- Charged or channelled by holding the skill key

## Obtaining

- Intrinsic skill of: [Dragonewt](Dragonewt-(Tensura-Reincarnated)), [True Dragonewt](True-Dragonewt-(Tensura-Reincarnated)), [Divine Dragon](Divine-Dragon-(Tensura-Reincarnated)), [Lesser Nether Dragon](Lesser-Nether-Dragon-(TR-Nightmares)), [Medium Nether Dragon](Medium-Nether-Dragon-(TR-Nightmares)), [Scrap Dragon](Scrap-Dragon-(TR-Nightmares)), [Netherite Dragon](Netherite-Dragon-(TR-Nightmares)), [Divine Netherite Dragon](Divine-Netherite-Dragon-(TR-Nightmares)), [Corrupted Dragonkin](Corrupted-Dragonkin-(Ascension)), [Corrupted Dragon](Corrupted-Dragon-(Ascension)), [Cursed Dragon](Cursed-Dragon-(Ascension)), [Demonic Dragon](Demonic-Dragon-(Ascension)), [Demon Dragon God](Demon-Dragon-God-(Ascension)), [Ender Dragonewt](Ender-Dragonewt-(Ascension)), [Void Dragonewt](Void-Dragonewt-(Ascension)), [Abyssal Dragonewt](Abyssal-Dragonewt-(Ascension)), [Chaos Dragon](Chaos-Dragon-(Ascension))
- Innate to mobs: [Salamander](Salamander-(Tensura-Reincarnated))
- Listed in the `intrinsicSkills` config option (config/mysticism/race/sculk_config.toml): The list of intrinsic skills that the race gets.

## Related

- **Referenced by:** [Fire Breath](Fire-Breath-(Tensura-Reincarnated)), [Flame Manipulation](Flame-Manipulation-(Tensura-Reincarnated)), [Profaned Prominence](Profaned-Prominence-(Tensura-Mysticism)), [Reshiram](Reshiram-(Tensura-Mysticism)), [Dragon Slayer](Dragon-Slayer-(Ascension)), [The Slayer of Dragons](The-Slayer-of-Dragons-(Ascension))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/intrinsic_config.toml`](Tensura-Reincarnated-config-intrinsic_config).

| Option | Default | Description |
|---|---|---|
| `FlameBreath.magiculeCost` | 30 | Base Magicule Cost to activate. |
| `FlameBreath.damage` | 8 | The damage each second of the Flame Breath. |
| `FlameBreath.damageMastered` | 16 | The damage each second of the Flame Breath when mastered. |

Set in [`config/tensura/ability/ability_config.toml`](Tensura-Reincarnated-config-ability_config).

| Option | Default | Description |
|---|---|---|
| `Mastery.masteryHoldTick` | 60 | How long in tick the user need to hold down an ability to gain a mastery point for holding abilities. |
| `Mastery.masteryPoint` | 1 | The base value of how many mastery points the player gains when using an ability - Only applies for new players when changed cus this is an attribute. |
| `Mastery.masteryHitMultiplier` | 2 | The multiplier of mastery point the player gains when the ability hit a target. |
| `Mastery.masteryKillMultiplier` | 2 | The multiplier of mastery point the player gains when the ability kills a target. |
| `Mastery.masteryHoldTick` | 60 | How long in tick the user need to hold down an ability to gain a mastery point for holding abilities. |
| `Mastery.masteryActivateTime` | 10 | How many time the user need to activate some passive abilities (tick/on attack) to gain a mastery point for holding abilities. |

## Tags

`tensura:skills/flame_skills`, `tensura:skills/intrinsic_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/intrinsic-skills/flame-breath/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/intrinsic-skills/flame-breath/)</sub>

# Scale Armor

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Intrinsic Skills](Tensura-Reincarnated-Intrinsic-Skills)</small>

<div class="infobox">

![Scale Armor](assets/icons/tensura/skill/scale_armor.png)

| | |
|---|---|
| **Type** | Intrinsic Skill |
| **ID** | `tensura:scale_armor` |
| **Activation** | Toggle |

</div>

> Like the lizardmen, move through water and mud with no penalties while receiving a slight defense buff.

## How it works

- Can be toggled on and off
- Has a continuous (per-tick) effect

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| swim | 1 | add |
| armor | 6 | add |

## Obtaining

- Intrinsic skill of: [Lizardman](Lizardman-(Tensura-Reincarnated-race)), [Dragonewt](Dragonewt-(Tensura-Reincarnated)), [True Dragonewt](True-Dragonewt-(Tensura-Reincarnated)), [Divine Dragon](Divine-Dragon-(Tensura-Reincarnated)), [Corrupted Dragonkin](Corrupted-Dragonkin-(Ascension)), [Corrupted Dragon](Corrupted-Dragon-(Ascension)), [Cursed Dragon](Cursed-Dragon-(Ascension)), [Demonic Dragon](Demonic-Dragon-(Ascension)), [Demon Dragon God](Demon-Dragon-God-(Ascension)), [Ender Dragonewt](Ender-Dragonewt-(Ascension)), [Void Dragonewt](Void-Dragonewt-(Ascension)), [Abyssal Dragonewt](Abyssal-Dragonewt-(Ascension)), [Chaos Dragon](Chaos-Dragon-(Ascension))
- Innate to mobs: [Lizardman](Lizardman-(Tensura-Reincarnated)), [Megalodon](Megalodon-(Tensura-Reincarnated)), [Orc Disaster](Orc-Disaster-(Tensura-Reincarnated)), [Orc Lord](Orc-Lord-(Tensura-Reincarnated))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/intrinsic_config.toml`](Tensura-Reincarnated-config-intrinsic_config).

| Option | Default | Description |
|---|---|---|
| `ScaleArmor.swimMultiplier` | 2 | The swimming speed multiplier that the user gains when toggled. |
| `ScaleArmor.armorPoint` | 6 | The number of armor points that the user gains when toggled. |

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

`tensura:skills/intrinsic_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/intrinsic-skills/scale-armor/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/intrinsic-skills/scale-armor/)</sub>

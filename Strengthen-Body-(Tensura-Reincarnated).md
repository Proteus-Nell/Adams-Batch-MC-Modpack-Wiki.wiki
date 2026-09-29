# Strengthen Body

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Strengthen Body](assets/icons/tensura/skill/strengthen_body.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:strengthen_body` |
| **Activation** | Toggle |

</div>

> Strengthen your body to better protect yourself against attacks.

## How it works

- Can be toggled on and off
- Has a continuous (per-tick) effect
- Triggers when you take damage

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| armor | 5 | add |

## Obtaining

- Intrinsic skill of: [Giant](Giant-(Tensura-Reincarnated)), [Ancient Giant](Ancient-Giant-(Tensura-Reincarnated)), [Divine Giant](Divine-Giant-(Tensura-Reincarnated))
- Can be learned by: [Monkey Warrior](Monkey-Warrior-(Ascension)), [Monkey Martial Artist](Monkey-Martial-Artist-(Ascension)), [Monkey King](Monkey-King-(Ascension)), [Divine King](Divine-King-(Ascension)), [Sun Wukong](Sun-Wukong-(Ascension)), [Skeleton Warrior](Skeleton-Warrior-(Ascension)), [Death Knight](Death-Knight-(Ascension)), [Dullahan](Dullahan-(Ascension)), [Dark Lord Dullahan](Dark-Lord-Dullahan-(Ascension))
- Innate to mobs: [Folgen](Folgen-(Tensura-Reincarnated)), [Mark Lauren](Mark-Lauren-(Tensura-Reincarnated))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `StrengthenBody.epAcquirement` | 15,000 | EP Requirement for Learning. |
| `StrengthenBody.bonusArmor` | 5 | The bonus armor amount when activated. |
| `StrengthenBody.inputMultiplier` | 0.8 | The input damage multiplier that the user takes when activated. |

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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/strengthen-body/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/strengthen-body/)</sub>

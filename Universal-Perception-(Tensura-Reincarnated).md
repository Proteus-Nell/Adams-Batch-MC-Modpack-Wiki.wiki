# Universal Perception

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Universal Perception](assets/icons/tensura/skill/universal_perception.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:universal_perception` |
| **Activation** | Toggle, Press |

</div>

> Combine all magic, sound and heat sense to detect entities around.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | 25 |  |

## How it works

- Can be toggled on and off
- Activated by pressing the skill key
- Has a continuous (per-tick) effect

## Obtaining

- Intrinsic skill of: [Demon Slime](Demon-Slime-(Tensura-Reincarnated)), [God Slime](God-Slime-(Tensura-Reincarnated)), [High-Class Demon](High-Class-Demon-(TR-Nightmares)), [Slayer Fairy](Slayer-Fairy-(TR-Nightmares)), [Sacred qTree sChild](Sacred-qTree-sChild-(TR-Nightmares)), [Mutant Giant](Mutant-Giant-(TR-Nightmares)), [Earthshaker pDancer](Earthshaker-pDancer-(TR-Nightmares)), [Higher hGoddess](Higher-hGoddess-(TR-Nightmares)), [Goddess Princess](Goddess-Princess-(TR-Nightmares)), [Daughter pOf Light](Daughter-pOf-Light-(TR-Nightmares)), [sAccursed gGoddess](sAccursed-gGoddess-(TR-Nightmares)), [Lance hCorporal](Lance-hCorporal-(TR-Nightmares)), [Divine hSoldier](Divine-hSoldier-(TR-Nightmares))
- Listed in the `intrinsicPool` config option (config/nightmare/race/demon_clan_config.toml): Intrinsic pool (if used).
- Listed in the `grantedSkillIds` config option (config/tensuramoreskills-grand.toml): Skill IDs granted by Elfaria. Includes Albis so old Ars Weiss clones stay compatible, magic basics, transforms, senses, chant annulment,...

## Related

- **Summons / entities:** Tensura
- **Referenced by:** [Magic Sense](Magic-Sense-(Tensura-Reincarnated)), [Sense Heat Source](Sense-Heat-Source-(Tensura-Reincarnated)), [Sense Soundwave](Sense-Soundwave-(Tensura-Reincarnated)), [｢ Hastur, Lord of Starwind ｣](Hastur-Lord-of-Starwind-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `UniversalPerception.presenceSense` | 3 | The level of Presence Sense when activated. |
| `UniversalPerception.presenceRadius` | 20 | The bonus Presence Sense Radius when activated. |
| `UniversalPerception.heatRadius` | 30 | The radius in block that mobs and blocks around the user will be detected by heat sense. |
| `UniversalPerception.magiculeCost` | 25 | Magicule Cost to activate. |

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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/universal-perception/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/universal-perception/)</sub>

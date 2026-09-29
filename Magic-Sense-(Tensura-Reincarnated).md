# Magic Sense

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Magic Sense](assets/icons/tensura/skill/magic_sense.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:magic_sense` |
| **Activation** | Toggle, Press |

</div>

> Using magicule to sense entities around.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | 5 |  |

## How it works

- Can be toggled on and off
- Activated by pressing the skill key
- Has a continuous (per-tick) effect
- Does something when first learned
- Does something when mastered

## Obtaining

- Intrinsic skill of: [Lower-Class Demon](Lower-Class-Demon-(TR-Nightmares)), [Eidolon](Eidolon-(TR-Nightmares)), [Shadow Mimic](Shadow-Mimic-(TR-Nightmares)), [Lesser Mimic](Lesser-Mimic-(TR-Nightmares))
- Can be learned by: [Kitsune](Kitsune-(Ascension)), [3 Tailed Fox](3-Tailed-Fox-(Ascension)), [6 Tailed Fox](6-Tailed-Fox-(Ascension)), [9 Tailed Fox](9-Tailed-Fox-(Ascension)), [Divine Kitsune](Divine-Kitsune-(Ascension)), [Fledgling Bloodfiend](Fledgling-Bloodfiend-(Ascension)), [Kindred Bloodfiend](Kindred-Bloodfiend-(Ascension)), [Blood Noble](Blood-Noble-(Ascension)), [Elder Bloodfiend](Elder-Bloodfiend-(Ascension)), [Progenitor Bloodfiend](Progenitor-Bloodfiend-(Ascension)), [Whisper Djinn](Whisper-Djinn-(Ascension)), [Trickster Djinn](Trickster-Djinn-(Ascension)), [Phantom Djinn](Phantom-Djinn-(Ascension)), [Royal Djinn](Royal-Djinn-(Ascension)), [Wishbound Djinn](Wishbound-Djinn-(Ascension)), [Primordial Djinn](Primordial-Djinn-(Ascension)), [Ascended Djinn](Ascended-Djinn-(Ascension)), [Sovereign Djinn](Sovereign-Djinn-(Ascension)), [Infinite Djinn](Infinite-Djinn-(Ascension)), [Omniversal Djinn](Omniversal-Djinn-(Ascension)), [Gazer](Gazer-(Ascension)), [Spectator](Spectator-(Ascension)), [Mindwitness](Mindwitness-(Ascension)), [Gauth](Gauth-(Ascension)), [Beholder](Beholder-(Ascension)), [Death Tyrant](Death-Tyrant-(Ascension)), [Monkey King](Monkey-King-(Ascension)), [Divine King](Divine-King-(Ascension)), [Sun Wukong](Sun-Wukong-(Ascension)), [Mage Skeleton](Mage-Skeleton-(Ascension)), [Elder Lich](Elder-Lich-(Ascension)), [Lich](Lich-(Ascension)), [Lich King](Lich-King-(Ascension))
- Innate to mobs: [Arch Daemon](Arch-Daemon-(Tensura-Reincarnated)), [Beast Gnome](Beast-Gnome-(Tensura-Reincarnated)), [Charybdis](Charybdis-(Tensura-Reincarnated)), [Gazel Dwargo](Gazel-Dwargo-(Tensura-Reincarnated)), [Greater Daemon](Greater-Daemon-(Tensura-Reincarnated)), [Hinata Sakaguchi](Hinata-Sakaguchi-(Tensura-Reincarnated)), [Lesser Daemon](Lesser-Daemon-(Tensura-Reincarnated)), [Mai Furuki](Mai-Furuki-(Tensura-Reincarnated)), [Shizu](Shizu-(Tensura-Reincarnated)), [Memoires](Memoires-(Tensura-Mysticism))
- Listed in the `charybdisCoreFusingSkills` config option (config/tensura/block_config.toml): List of Skills that can be obtained from fusing with Inert Charybdis Core using Degenerate and similar abilities.
- Listed in the `charybdisCoreFusingSkillsActive` config option (config/tensura/block_config.toml): List of Skills that can be obtained from fusing with Active Charybdis Core using Degenerate and similar abilities.
- Listed in the `intrinsicPool` config option (config/nightmare/race/demon_clan_config.toml): List of intrinsic skills Lower Class Demon can randomly receive.
- Listed in the `grantedSkillIds` config option (config/tensuramoreskills-grand.toml): Skill IDs granted by Elfaria. Includes Albis so old Ars Weiss clones stay compatible, magic basics, transforms, senses, chant annulment,...
- Listed in the `intrinsicSkills` config option (config/mysticism/race/direwolf/direwolf_config.toml): The list of intrinsic skills that the race gets.

## Related

- **Related skills:** [Danger Sense](Danger-Sense-(Tensura-Reincarnated)), [Sense Soundwave](Sense-Soundwave-(Tensura-Reincarnated)), [Sense Heat Source](Sense-Heat-Source-(Tensura-Reincarnated)), [Universal Perception](Universal-Perception-(Tensura-Reincarnated))
- **Referenced by:** [Danger Sense](Danger-Sense-(Tensura-Reincarnated)), [Sense Heat Source](Sense-Heat-Source-(Tensura-Reincarnated)), [Sense Soundwave](Sense-Soundwave-(Tensura-Reincarnated))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `MagicSense.presenceSensePress` | 0.5 | The level of Presence Sense when activated. |
| `MagicSense.presenceSenseMastered` | 1 | The level of Presence Sense when activated with mastery. |
| `MagicSense.magiculeCost` | 5 | Magicule Cost to activate. |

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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/magic-sense/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/magic-sense/)</sub>

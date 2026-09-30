# Dragon Eye

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Intrinsic Skills](Tensura-Reincarnated-Intrinsic-Skills)</small>

<div class="infobox">

![Dragon Eye](assets/icons/tensura/skill/dragon_eye.png)

| | |
|---|---|
| **Type** | Intrinsic Skill |
| **ID** | `tensura:dragon_eye` |
| **Activation** | Press, Hold |

</div>

> Use your powerful sight to access the power of any entities and see in the far distance.

## How it works

- Activated by pressing the skill key
- Charged or channelled by holding the skill key
- Triggers when the held key is released
- Adjusted by scrolling while active

## Obtaining

- Intrinsic skill of: [Dragonewt](Dragonewt-(Tensura-Reincarnated)), [True Dragonewt](True-Dragonewt-(Tensura-Reincarnated)), [Divine Dragon](Divine-Dragon-(Tensura-Reincarnated)), [Lesser Dragon](Lesser-Dragon-(TR-Nightmares)), [Medium Dragon](Medium-Dragon-(TR-Nightmares)), [Arch Dragon](Arch-Dragon-(TR-Nightmares)), [Element Dragon](Element-Dragon-(TR-Nightmares)), [Dragon Lord](Dragon-Lord-(TR-Nightmares)), [Divine Dragon Lord](Divine-Dragon-Lord-(TR-Nightmares)), [Lesser Daemonic Dragon](Lesser-Daemonic-Dragon-(TR-Nightmares)), [Medium Daemonic Dragon](Medium-Daemonic-Dragon-(TR-Nightmares)), [Arch Daemonic Dragon](Arch-Daemonic-Dragon-(TR-Nightmares)), [Daemonic Dragon Lord](Daemonic-Dragon-Lord-(TR-Nightmares)), [Devil Dragon Lord](Devil-Dragon-Lord-(TR-Nightmares)), [Lesser Holy Dragon](Lesser-Holy-Dragon-(TR-Nightmares)), [Medium Holy Dragon](Medium-Holy-Dragon-(TR-Nightmares)), [Saint Dragon](Saint-Dragon-(TR-Nightmares)), [Heavenly Dragon](Heavenly-Dragon-(TR-Nightmares)), [Divine Heavenly Dragon](Divine-Heavenly-Dragon-(TR-Nightmares)), [Lesser Nether Dragon](Lesser-Nether-Dragon-(TR-Nightmares)), [Medium Nether Dragon](Medium-Nether-Dragon-(TR-Nightmares)), [Scrap Dragon](Scrap-Dragon-(TR-Nightmares)), [Netherite Dragon](Netherite-Dragon-(TR-Nightmares)), [Divine Netherite Dragon](Divine-Netherite-Dragon-(TR-Nightmares)), [Lesser Ender Dragon](Lesser-Ender-Dragon-(TR-Nightmares)), [Medium Ender Dragon](Medium-Ender-Dragon-(TR-Nightmares)), [Ender Dragon Prince](Ender-Dragon-Prince-(TR-Nightmares)), [Void Dragon](Void-Dragon-(TR-Nightmares)), [Divine Void Dragon](Divine-Void-Dragon-(TR-Nightmares)), [Lesser Zombie Dragon](Lesser-Zombie-Dragon-(TR-Nightmares)), [Medium Zombie Dragon](Medium-Zombie-Dragon-(TR-Nightmares)), [Death Dragon](Death-Dragon-(TR-Nightmares)), [Gehenna Dragon](Gehenna-Dragon-(TR-Nightmares)), [Divine Gehenna Dragon](Divine-Gehenna-Dragon-(TR-Nightmares)), [Lesser Thrall Dragon](Lesser-Thrall-Dragon-(TR-Nightmares)), [Greater Thrall Dragon](Greater-Thrall-Dragon-(TR-Nightmares)), [Vampiric Dragon](Vampiric-Dragon-(TR-Nightmares)), [Vampiric Dragon Lord](Vampiric-Dragon-Lord-(TR-Nightmares)), [Divine Vampiric Dragon Lord](Divine-Vampiric-Dragon-Lord-(TR-Nightmares)), [High Class Saiyan](High-Class-Saiyan-(Elite-Tensura)), [Divine Saiyan](Divine-Saiyan-(Elite-Tensura)), [Corrupted Dragonkin](Corrupted-Dragonkin-(Ascension)), [Corrupted Dragon](Corrupted-Dragon-(Ascension)), [Cursed Dragon](Cursed-Dragon-(Ascension)), [Demonic Dragon](Demonic-Dragon-(Ascension)), [Demon Dragon God](Demon-Dragon-God-(Ascension)), [Ender Dragonewt](Ender-Dragonewt-(Ascension)), [Void Dragonewt](Void-Dragonewt-(Ascension)), [Abyssal Dragonewt](Abyssal-Dragonewt-(Ascension)), [Chaos Dragon](Chaos-Dragon-(Ascension))
- Listed in the `intrinsicPool` config option (config/nightmare/race/chimera_config.toml): List of intrinsic skills Lesser Chimera can randomly receive.
- Listed in the `intrinsicPool` config option (config/nightmare/race/chimera_config.toml): List of intrinsic skills Greater Chimera can randomly receive.
- Listed in the `intrinsicPool` config option (config/nightmare/race/chimera_config.toml): List of intrinsic skills Golden Chimera can randomly receive.
- Listed in the `intrinsicPool` config option (config/nightmare/race/chimera_config.toml): List of intrinsic skills Chimera Lord can randomly receive.
- Listed in the `intrinsicPool` config option (config/nightmare/race/chimera_config.toml): List of intrinsic skills Divine Chimera can randomly receive.
- Listed in the `intrinsicSkills` config option (config/nightmare/race/axolotl/salamander_config.toml): List of skills obtained by this race.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/dragonoid_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/wyrm_config.toml): The list of intrinsic skills that the race gets.

## Related

- **Summons / entities:** Tensura
- **Referenced by:** [Dragon Slayer](Dragon-Slayer-(Ascension))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/intrinsic_config.toml`](Tensura-Reincarnated-config-intrinsic_config).

| Option | Default | Description |
|---|---|---|
| `DragonEye.magiculeCost` | 0 | Magicule Cost to activate. |
| `DragonEye.maxZoom` | 50 | The Max Zoom Multiplier. |
| `DragonEye.maxSenseRadius` | 100 | The Max Bonus Presence Sense Radius when activated. |
| `DragonEye.senseLevel` | 1 | The Bonus Presence Sense Level when activated. |
| `DragonEye.senseLevelMastered` | 2 | The Bonus Presence Sense Level when activated with Mastery. |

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

`tensura:skills/intrinsic_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/intrinsic-skills/dragon-eye/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/intrinsic-skills/dragon-eye/)</sub>

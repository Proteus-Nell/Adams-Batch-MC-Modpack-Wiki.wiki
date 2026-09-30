# Divine Ki Release

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Intrinsic Skills](Tensura-Reincarnated-Intrinsic-Skills)</small>

<div class="infobox">

![Divine Ki Release](assets/icons/tensura/skill/divine_ki_release.png)

| | |
|---|---|
| **Type** | Intrinsic Skill |
| **ID** | `tensura:divine_ki_release` |
| **Activation** | Toggle |

</div>

> Use your Divine Ki to amplify your battlewill to deal more damage and destroy weaker equipment.

## How it works

- Can be toggled on and off
- Triggers when you damage a target
- Triggers on melee contact

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| degrade | 1 | add |

## Obtaining

- Intrinsic skill of: [Divine Beast](Divine-Beast-(Tensura-Reincarnated)), [Divine Bird](Divine-Bird-(Tensura-Reincarnated)), [Divine Oni](Divine-Oni-(Tensura-Reincarnated)), [Divine Fighter](Divine-Fighter-(Tensura-Reincarnated)), [Divine Giant](Divine-Giant-(Tensura-Reincarnated)), [Divine Boar](Divine-Boar-(Tensura-Reincarnated)), [Divine Dragon](Divine-Dragon-(Tensura-Reincarnated)), [Divine Fish](Divine-Fish-(Tensura-Reincarnated)), [Divine Elf](Divine-Elf-(Tensura-Reincarnated)), [Divine Human](Divine-Human-(Tensura-Reincarnated)), [Divine Dwarf](Divine-Dwarf-(Tensura-Reincarnated)), [God Slime](God-Slime-(Tensura-Reincarnated)), [Divine Vampire](Divine-Vampire-(Tensura-Reincarnated)), [Divine Skeleton](Divine-Skeleton-(Tensura-Reincarnated)), [Devil Lord](Devil-Lord-(Tensura-Reincarnated)), [Divine Chimera](Divine-Chimera-(TR-Nightmares)), [Divine Dragon Lord](Divine-Dragon-Lord-(TR-Nightmares)), [Divine Gehenna Dragon](Divine-Gehenna-Dragon-(TR-Nightmares)), [Divine Fox](Divine-Fox-(TR-Nightmares)), [Knight of Black](Knight-of-Black-(TR-Nightmares)), [pTrue qFairy pKing](pTrue-qFairy-pKing-(TR-Nightmares)), [Guardian Of qThe Tree](Guardian-Of-qThe-Tree-(TR-Nightmares)), [Divine Saiyan](Divine-Saiyan-(Elite-Tensura)), [Divine Majin Elemental](Divine-Majin-Elemental-(Tensura-Mysticism)), [Divine Elemental](Divine-Elemental-(Tensura-Mysticism)), [Chaos Metalloid](Chaos-Metalloid-(Tensura-Mysticism)), [Devil Doll](Devil-Doll-(Tensura-Mysticism)), [Archangel](Archangel-(Ascension)), [Seraphim](Seraphim-(Ascension)), [Divine Angel](Divine-Angel-(Ascension)), [Fallen Angel](Fallen-Angel-(Ascension)), [Cosmic Deity](Cosmic-Deity-(Ascension)), [Chaotic Deity](Chaotic-Deity-(Ascension)), [6 Tailed Fox](6-Tailed-Fox-(Ascension)), [9 Tailed Fox](9-Tailed-Fox-(Ascension)), [Divine Kitsune](Divine-Kitsune-(Ascension)), [Royal Djinn](Royal-Djinn-(Ascension)), [Wishbound Djinn](Wishbound-Djinn-(Ascension)), [Primordial Djinn](Primordial-Djinn-(Ascension)), [Ascended Djinn](Ascended-Djinn-(Ascension)), [Sovereign Djinn](Sovereign-Djinn-(Ascension)), [Infinite Djinn](Infinite-Djinn-(Ascension)), [Omniversal Djinn](Omniversal-Djinn-(Ascension)), [Chaos Dragon](Chaos-Dragon-(Ascension)), [Beholder](Beholder-(Ascension)), [Death Tyrant](Death-Tyrant-(Ascension)), [Divine King](Divine-King-(Ascension)), [Sun Wukong](Sun-Wukong-(Ascension))
- Listed in the `intrinsicSkills` config option (config/nightmare/race/scholar_config.toml): List of skills obtained by this race.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/restricted_human_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/dragonoid_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/phantom_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/sculk_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/forgotten_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/wyrm_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/angel_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/direwolf/direwolf_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/beetle_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/centipede_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/ant_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/scorpion_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/mantis_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/wasp_config.toml): The list of intrinsic skills that the race gets.

## Related

- **Summons / entities:** Tensura
- **Referenced by:** [｢ Alternative, Proxy Rights ｣](Alternative-Proxy-Rights-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/intrinsic_config.toml`](Tensura-Reincarnated-config-intrinsic_config).

| Option | Default | Description |
|---|---|---|
| `DivineKiRelease.battlewillDamage` | 50 | The bonus battlewill damage when toggled. |
| `DivineKiRelease.battlewillDamageMastered` | 100 | The bonus battlewill damage when toggled with mastery. |
| `DivineKiRelease.durabilityBreak` | 3 | The multiplier of the durability break of the target's equipments when damaged by user's physical/battlewill attack. |
| `DivineKiRelease.durabilityBreakMastered` | 5 | The multiplier of the durability break of the target's equipments when damaged by user's physical/battlewill attack when mastered. |

## Tags

`tensura:skills/intrinsic_skills`, `tensura:skills/restricted_learnable`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/intrinsic-skills/divine-ki-release/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/intrinsic-skills/divine-ki-release/)</sub>

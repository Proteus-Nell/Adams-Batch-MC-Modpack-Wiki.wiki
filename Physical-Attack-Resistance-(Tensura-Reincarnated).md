# Physical Attack Resistance

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Resistance Skills](Tensura-Reincarnated-Resistance-Skills)</small>

<div class="infobox">

![Physical Attack Resistance](assets/icons/tensura/skill/physical_attack_resistance.png)

| | |
|---|---|
| **Type** | Resistance Skill |
| **ID** | `tensura:physical_attack_resistance` |
| **Acquisition cost (MP)** | 1,000 or 100 |
| **Activation** | Toggle |

</div>

> Ignore weaker physical attacks or reduce the damage from stronger blows.

## How it works

- Can be toggled on and off
- Triggers when you are attacked
- Triggers when you take damage
- Triggers when an effect is applied to you

## Obtaining

- Intrinsic skill of: [Metal Slime](Metal-Slime-(Tensura-Reincarnated-race)), [Wight](Wight-(Tensura-Reincarnated)), [Wight King](Wight-King-(Tensura-Reincarnated)), [Spirit Skeleton](Spirit-Skeleton-(Tensura-Reincarnated)), [Divine Skeleton](Divine-Skeleton-(Tensura-Reincarnated)), [Middle-Class Demon](Middle-Class-Demon-(TR-Nightmares)), [Lesser Giant](Lesser-Giant-(TR-Nightmares)), [Giant Warrior](Giant-Warrior-(TR-Nightmares)), [Giant Dancer](Giant-Dancer-(TR-Nightmares)), [Medium hGoddess](Medium-hGoddess-(TR-Nightmares)), [Nameless Goddess](Nameless-Goddess-(TR-Nightmares)), [Brother Of Chaos](Brother-Of-Chaos-(TR-Nightmares)), [Perfect Doppelganger](Perfect-Doppelganger-(TR-Nightmares)), [Eidolon](Eidolon-(TR-Nightmares)), [Elemental Lord](Elemental-Lord-(Tensura-Mysticism)), [Majin Elemental Lord](Majin-Elemental-Lord-(Tensura-Mysticism)), [Divine Majin Elemental](Divine-Majin-Elemental-(Tensura-Mysticism)), [Divine Elemental](Divine-Elemental-(Tensura-Mysticism)), [Cursed Mariner](Cursed-Mariner-(Ascension)), [Cursed Dreadnaught](Cursed-Dreadnaught-(Ascension)), [Phantom Corsair](Phantom-Corsair-(Ascension)), [Davy Jones](Davy-Jones-(Ascension))
- Can be learned by: [Giant Frog](Giant-Frog-(Ascension)), [Poison Toad](Poison-Toad-(Ascension)), [Swamp Sovereign](Swamp-Sovereign-(Ascension)), [Bog Ancient](Bog-Ancient-(Ascension)), [Venom Lord](Venom-Lord-(Ascension)), [Frog Monarch](Frog-Monarch-(Ascension)), [Elder Bloodfiend](Elder-Bloodfiend-(Ascension)), [Progenitor Bloodfiend](Progenitor-Bloodfiend-(Ascension)), [Chaos Dragon](Chaos-Dragon-(Ascension)), [Monkey](Monkey-(Ascension)), [Monkey Warrior](Monkey-Warrior-(Ascension)), [Monkey Martial Artist](Monkey-Martial-Artist-(Ascension)), [Monkey King](Monkey-King-(Ascension)), [Divine King](Divine-King-(Ascension)), [Sun Wukong](Sun-Wukong-(Ascension))
- Innate to mobs: [Charybdis](Charybdis-(Tensura-Reincarnated)), [Gazel Dwargo](Gazel-Dwargo-(Tensura-Reincarnated)), [Hinata Sakaguchi](Hinata-Sakaguchi-(Tensura-Reincarnated)), [Metal Slime](Metal-Slime-(Tensura-Reincarnated)), [Shizu](Shizu-(Tensura-Reincarnated))
- Listed in the `learnableResistances` config option (config/tensura/reincarnation_config.toml): List of Resistances that can be available for learning when a player or an entity joins the world.
- Listed in the `hardResistances` config option (config/tensura/ability/skill/resistance_config.toml): The List of Resistance that are considered to be hard to acquire
- Listed in the `intrinsicSkills` config option (config/nightmare/race/axolotl/axolotl_config.toml): List of skills obtained by this race.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/phantom_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/angel_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/beetle_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/mantis_config.toml): The list of intrinsic skills that the race gets.
- Listed in the `intrinsicSkills` config option (config/mysticism/race/insect/wasp_config.toml): The list of intrinsic skills that the race gets.

## Related

- **Related skills:** [Physical Attack Nullification](Physical-Attack-Nullification-(Tensura-Reincarnated))
- **Referenced by:** [Stripes](Stripes-(TR-Nightmares)), [Naberius](Naberius-(TensuraMoreSkills))

## Stats (config defaults)

Set in [`config/tensura/ability/skill_config.toml`](Tensura-Reincarnated-config-skill_config).

| Option | Default | Description |
|---|---|---|
| `mpAcquirementNullification` | 1,000 | The base Magicule Acquirement Cost for Nullification Skills. |
| `mpAcquirementResistance` | 100 | The base Magicule Acquirement Cost for Resistance Skills. |

Set in [`config/tensura/ability/skill/resistance_config.toml`](Tensura-Reincarnated-config-resistance_config).

| Option | Default | Description |
|---|---|---|
| `EasyResistance.easyResistances` | "tensura:corrosion_resistance", "tensura:poison_resistance", "tensura:paralysis_resistance" | The List of Resistance that are considered to be easy to acquire |
| `EasyResistance.easyResistances` | "tensura:corrosion_resistance", "tensura:poison_resistance", "tensura:paralysis_resistance" | The List of Resistance that are considered to be easy to acquire |
| `EasyResistance.easyResistanceDamageRequirement` | 5 | The amount of damage that a player need to take at once to acquire 1 learning point for an easy Resistance |
| `EasyResistance.easyResistancePointRequirement` | 350 | The amount of learning points that a player need to have to acquire an easy Resistance |
| `MediumResistance.mediumResistances` | "tensura:cold_resistance", "tensura:heat_resistance", "tensura:darkness_attack_resistance", "tensura:earth_attack_resistance", "tensura:flame_attack_resistance", "tensura:light_attack_resistance", "tensura:spatial_attack_resistance", "tensura:water_attack_resistance", "tensura:wind_attack_resistance", "tensura:gravity_attack_resistance", "tensura:holy_attack_resistance", "tensura:electricity_resistance", "tensura:pain_resistance", "tensura:thermal_fluctuation_resistance" | The List of Resistance that are considered to be medium to acquire |
| `MediumResistance.mediumResistances` | "tensura:cold_resistance", "tensura:heat_resistance", "tensura:darkness_attack_resistance", "tensura:earth_attack_resistance", "tensura:flame_attack_resistance", "tensura:light_attack_resistance", "tensura:spatial_attack_resistance", "tensura:water_attack_resistance", "tensura:wind_attack_resistance", "tensura:gravity_attack_resistance", "tensura:holy_attack_resistance", "tensura:electricity_resistance", "tensura:pain_resistance", "tensura:thermal_fluctuation_resistance" | The List of Resistance that are considered to be medium to acquire |
| `MediumResistance.mediumResistanceDamageRequirement` | 15 | The amount of damage that a player need to take at once to acquire 1 learning point for a medium Resistance |
| `MediumResistance.mediumResistancePointRequirement` | 500 | The amount of learning points that a player need to have to acquire a medium Resistance |
| `HardResistance.hardResistances` | "tensura:physical_attack_resistance", "tensura:spiritual_attack_resistance", "tensura:abnormal_condition_resistance", "tensura:magic_resistance" | The List of Resistance that are considered to be hard to acquire |
| `HardResistance.hardResistances` | "tensura:physical_attack_resistance", "tensura:spiritual_attack_resistance", "tensura:abnormal_condition_resistance", "tensura:magic_resistance" | The List of Resistance that are considered to be hard to acquire |
| `HardResistance.hardResistanceDamageRequirement` | 20 | The amount of damage that a player need to take at once to acquire 1 learning point for a hard Resistance |
| `HardResistance.hardResistancePointRequirement` | 700 | The amount of learning points that a player need to have to acquire a hard Resistance |
| `hpDamageBypassNullification` | -1 | How many times of current HP that incoming damage value needs to be higher to deal damage to the user with Nullifications<br>-1 = always applied regardless of HP |
| `hpDamageBypassResistance` | 0.5 | How many times of current HP that incoming damage value needs to be higher to deal damage to the user with Resistances<br>-1 = always applied regardless of HP |
| `nullificationDamageMultiplier` | 0 | The multiplier that will be applied on incoming damage when the damage went through Nullifications |
| `resistanceDamageMultiplier` | 0.5 | The multiplier that will be applied on incoming damage when the damage went through Resistances |
| `damagePointMultiplier` | 10 | The multiplier of learning point requirement for damage points that the skill to reach for 1 learning point |

## Tags

`tensura:skills/resistance_skills`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/resistance-skills/physical-attack-resistance/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/resistance-skills/physical-attack-resistance/)</sub>

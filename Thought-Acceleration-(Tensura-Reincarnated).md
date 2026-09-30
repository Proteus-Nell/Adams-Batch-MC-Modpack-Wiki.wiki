# Thought Acceleration

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Extra Skills](Tensura-Reincarnated-Extra-Skills)</small>

<div class="infobox">

![Thought Acceleration](assets/icons/tensura/skill/thought_acceleration.png)

| | |
|---|---|
| **Type** | Extra Skill |
| **ID** | `tensura:thought_acceleration` |
| **Activation** | Toggle |

</div>

> Increase the speed at which you think to cast magic more quickly as well as to increase your reaction speed.

## How it works

- Can be toggled on and off
- Has a continuous (per-tick) effect

### Attribute changes

| Attribute | Amount | Operation |
|---|---|---|
| chantSpeed | 2 | add |
| invulnerability | 1 | add |
| speed | 0.02 mastered, 0.01 otherwise | add |
| attackSpeed | 0.4 mastered, 0.2 otherwise | add |

## Obtaining

- Can be learned by: [Cosmic Deity](Cosmic-Deity-(Ascension)), [Chaotic Deity](Chaotic-Deity-(Ascension)), [Bog Ancient](Bog-Ancient-(Ascension)), [Frog Monarch](Frog-Monarch-(Ascension)), [6 Tailed Fox](6-Tailed-Fox-(Ascension)), [9 Tailed Fox](9-Tailed-Fox-(Ascension)), [Divine Kitsune](Divine-Kitsune-(Ascension)), [Royal Djinn](Royal-Djinn-(Ascension)), [Wishbound Djinn](Wishbound-Djinn-(Ascension)), [Primordial Djinn](Primordial-Djinn-(Ascension)), [Ascended Djinn](Ascended-Djinn-(Ascension)), [Sovereign Djinn](Sovereign-Djinn-(Ascension)), [Infinite Djinn](Infinite-Djinn-(Ascension)), [Omniversal Djinn](Omniversal-Djinn-(Ascension)), [Davy Jones](Davy-Jones-(Ascension)), [Abyssal Dragonewt](Abyssal-Dragonewt-(Ascension)), [Chaos Dragon](Chaos-Dragon-(Ascension)), [Spectator](Spectator-(Ascension)), [Mindwitness](Mindwitness-(Ascension)), [Gauth](Gauth-(Ascension)), [Beholder](Beholder-(Ascension)), [Death Tyrant](Death-Tyrant-(Ascension)), [Monkey King](Monkey-King-(Ascension)), [Divine King](Divine-King-(Ascension)), [Sun Wukong](Sun-Wukong-(Ascension)), [Mage Skeleton](Mage-Skeleton-(Ascension)), [Elder Lich](Elder-Lich-(Ascension)), [Lich](Lich-(Ascension)), [Lich King](Lich-King-(Ascension))
- Innate to mobs: [Kyoya Tachibana](Kyoya-Tachibana-(Tensura-Reincarnated))

## Related

- **Summons / entities:** Tensura
- **Referenced by:** [｢ Hastur, Lord of Starwind ｣](Hastur-Lord-of-Starwind-(TR-Nightmares))

## Stats (config defaults)

Set in [`config/tensura/ability/skill/extra_config.toml`](Tensura-Reincarnated-config-extra_config).

| Option | Default | Description |
|---|---|---|
| `ThoughtAcceleration.epAcquirement` | 8,000 | EP Requirement for Learning. |
| `ThoughtAcceleration.chantSpeed` | 2 | The chant speed multiplier when activated. |
| `ThoughtAcceleration.movementSpeed` | 0.01 | The bonus movement speed when activated. |
| `ThoughtAcceleration.movementSpeedMastered` | 0.02 | The bonus movement speed when activated with mastery. |
| `ThoughtAcceleration.attackSpeed` | 0.2 | The bonus movement speed when activated. |
| `ThoughtAcceleration.attackSpeedMastered` | 0.4 | The bonus movement speed when activated with mastery. |
| `ThoughtAcceleration.dodgeInvulnerability` | 1 | The bonus dodge invulnerability when toggled. |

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
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/thought-acceleration/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/extra-skills/thought-acceleration/)</sub>

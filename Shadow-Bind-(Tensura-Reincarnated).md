# Shadow Bind

<small>[Tensura: Reincarnated](Tensura-Reincarnated) &rsaquo; [Abilities](Tensura-Reincarnated-Abilities) &rsaquo; [Spiritual Magic](Tensura-Reincarnated-Spiritual-Magic)</small>

<div class="infobox">

![Shadow Bind](assets/icons/tensura/skill/shadow_bind.png)

| | |
|---|---|
| **Type** | Spiritual Magic |
| **ID** | `tensura:shadow_bind` |
| **Element** | Darkness |
| **Max mastery** | 100 / 500 / 1,000 / 10,000 |
| **Activation** | Hold |

</div>

> If the target is standing in shadows, bind them and deal spiritual damage.

## Costs

| When | Magicule (MP) | Aura (AP) |
|---|---|---|
| Always | 1,000 |  |

## How it works

- Triggers when the held key is released

## Obtaining

- Removed and re-rolled when you change race

## Related

- **Related skills:** [Darkness Attack Nullification](Darkness-Attack-Nullification-(Tensura-Reincarnated)), [Darkness Attack Resistance](Darkness-Attack-Resistance-(Tensura-Reincarnated))
- **Effects:** [Movement Interference](Movement-Interference-(Tensura-Reincarnated))
- **Summons / entities:** Shadow Bind Hands, Tensura
- **Referenced by:** [Witch of Envy, Satella](Witch-of-Envy-Satella-(TensuraMoreSkills)), [Satella](Satella-(TensuraMoreSkills))

## Stats (config defaults)

Set in [`config/tensura/ability/magic/spiritual_config.toml`](Tensura-Reincarnated-config-spiritual_config).

| Option | Default | Description |
|---|---|---|
| `ShadowBind.castTime` | 40 | Cast time in tick. |
| `ShadowBind.castTimeMastered` | 40 | Cast time in tick when mastered. |
| `ShadowBind.magiculeCost` | 1,000 | Magicule Cost to cast. |
| `ShadowBind.range` | 10 | The range in block of the magic. |
| `ShadowBind.bindLevel` | 10 | The level of the Movement Interference effect when the hands catch a target (-10% speed each level). |
| `ShadowBind.bindLevelResisted` | 2 | The level of the Movement Interference effect when the hands catch a target with Darkness Attack Resistance. |
| `ShadowBind.bindDamage` | 10 | The amount of Spiritual damage dealt on targets when applied with the Shadow Bind effect. |
| `ShadowBind.bindDamageMastered` | 0.01 | The bonus multiplier of the target's Spiritual damage dealt when mastered. |
| `ShadowBind.bindDuration` | 200 | The duration of the Shadow Bind effect. |

Set in [`config/tensura/ability/magic_config.toml`](Tensura-Reincarnated-config-magic_config).

| Option | Default | Description |
|---|---|---|
| `SpiritualMagic.masteryLesser` | 100 | The max amount of mastery point for Lesser Spiritual Magic. |
| `SpiritualMagic.masteryLesser` | 100 | The max amount of mastery point for Lesser Spiritual Magic. |
| `SpiritualMagic.masteryMedium` | 500 | The max amount of mastery point for Medium Spiritual Magic. |
| `SpiritualMagic.masteryGreater` | 1,000 | The max amount of mastery point for Greater Spiritual Magic. |
| `SpiritualMagic.masteryLord` | 10,000 | The max amount of mastery point for Lord Spiritual Magic. |

## Tags

`tensura:skills/reset_with_race`, `tensura:skills/spiritual_magic`

---
<sub>Also on the website: [https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/spiritual-magic/shadow-bind/](https://Proteus-Nell.github.io/Adams-Batch-MC-Modpack-Wiki/tensura-reincarnated/abilities/spiritual-magic/shadow-bind/)</sub>

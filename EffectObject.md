## Overview

New to v3, the `effects` field may be a string or an object described below. This is a major change from v2, where effects were always a string.

The EffectObject is a bundle of optional properties that are handled mechanically by COMP/CON. These are not required, but will allow for more complete automation in COMP/CON's active mode. Not including an EffectObject will not prevent the item from being used, but users will have to manually track effects in the COMP/CON UI.

If only a string is provided, COMP/CON will generate an empty `effect` object with the string as the description. This preserves backwards compatibility with v2 LCPs, and is useful for items that have no effect, but still need to be defined in the data.

## Definition

```ts
effect: {
  "description": string,
  "bonus_damage"?: IBonusDamageData,
  "resistance"?: IResistanceData,
  "effect_bonus"?: IBonusData,
  "apply_bonus"?: IBonusData,
  "save"?: ISaveRollData,
}
```

## Required Fields

### description

The description of the effect. This is a string that will be displayed in Compendium content and equipment panels. If the effect is a string, this field will be set to the string value. If the effect is an object, this field is required.

## Optional Fields

## IBonusDamageData

When an item with a bonus damage effect is used or activated, the bonus damage is added to a queue that resolves when its conditions are met (`crit`, `target`, `allowed_types`, and so on) by a future action. The bonus damage is cleared from the queue when it is applied, or when it exceeds its `duration`.

### Definition

```ts
{
		"damage"?: IDamageData,
		"override"?: boolean,
		"frequency"?: string,
    "immediate"?: boolean,
    "crit"?: boolean,
    "ap"?: boolean,
		"target"?: Target, // enum, see below
		"allowed_types"?: WeaponType[],
		"allowed_sizes"?: WeaponSize[],
		"duration"?: EffectDuration
},
```

### damage

Bonus damage objects can take a new damage type: `inherit`. This is only available to bonus damage and will be replaced with the damage type of the parent item. If the parent or triggering item has no damage type, damage is set to `kinetic`.

See [ItemDamageData](https://github.com/massif-press/lancer-data/wiki/damage-and-range#damage)

### override

If set to `true` any damage from the parent item **will not be applied**.

### frequency

`frequency` defines how often the bonus damage _can be applied_. For example, a value of `1/round` means that the bonus damage can be applied once per round, but if the action is used multiple times in a round, the bonus damage will only apply once. Defaults to `Unlimited`.

See [Frequency](https://github.com/massif-press/lancer-data/wiki/idamagedata).

### immediate

If set to `true`, the bonus damage will be applied immediately, rather than being queued. This is useful for effects that need to be applied immediately. Defaults to `false`.

### crit

Only apply this damage if the triggering attack is a critical hit. Defaults to `false`.

### ap

Ignore target armor for this damage. Defaults to `false`.

### target

a string of `all`, `first`, or `one`. This defines how many targets the bonus damage will apply to. If not set, defaults to `all`.

| string  | effect                         |
| ------- | ------------------------------ |
| `all`   | all targets damaged in attack  |
| `first` | first target damaged in attack |
| `one`   | one target in the attack       |

### allowed_types

Weapon types the mod **can** be applied to. Overrides `restricted_types`. If this field is omitted, the mod will be allowed on all weapon types. This field is an array of `WeaponType` values, one of `"Rifle" | "Cannon" | "Launcher" | "CQB" | "Nexus" | "Melee"`

### allowed_sizes

Weapon sizes (mount requirement) the mod **can** be applied to. Overrides `restricted_sizes`. If this field is omitted, the mod will be allowed on all weapon sizes. This field is an array of `WeaponSize` values, one of `"Main" | "Heavy" | "Aux" | "Superheavy"`

### duration

See [Bonus Duration](https://github.com/massif-press/lancer-data/wiki/bonuses#duration)

## effect_bonus

Confers a [Bonus](https://github.com/massif-press/lancer-data/wiki/bonuses) to the **owner** PC or NPC.

## apply_bonus

Confers a [Bonus](https://github.com/massif-press/lancer-data/wiki/bonuses) to the **target** PC or NPC.

## IResistanceData

```ts
{
  "immune"?: boolean,
  "damage_types"?: DamageType[],
  "range_types"?: RangeType[],
  "special_range"?: SpecialRange,
  "weapon_types"?: WeaponType[],
  "weapon_sizes"?: WeaponSize[],
  "bonus_ids"?: string[],
  "duration"?: EffectDuration,
}
```

### immune

Confers immunity (no damage) instead of resistance (half damage). Defaults to `false`.

### damage_types

Confers resistance to the listed damage types. Defaults to `all`.

### range_types

Confers resistance to the listed range types. Defaults to `all`.

### special_range

This is not mechanically handled by COMP/CON but is included for VTT integrations.

Takes the following object:

```ts
{
  comparator: 'lt' | 'gt' | 'eq' | 'lte' | 'gte',
  val: number
}
```

Less than/greater than/equal to/less than or equal/greater than or equal to value X, which must be a positive integer.

### weapon_types

Confers resistance to attacks made from one or more of the following weapon types: `Rifle`, `Cannon`, `Launcher`, `CQB`, `Nexus`, `Melee`. Defaults to `all`.

### weapon_sizes

Confers resistance to attacks made from one or more of the following weapon sizes: `Main`, `Heavy`, `Aux`, `Superheavy`. Defaults to `all`.

### bonuses

Takes an array of [Bonus](https://github.com/massif-press/lancer-data/wiki/bonuses) IDs. These bonuses cannot be applied and will not affect the item owner (PC or NPC) for the duration of the resistance.

This is used to grant immunity to status effects by applying the bonus ID of the status. See [Bonus List](https://github.com/massif-press/lancer-data/wiki/bonuses#bonus-list)

### duration

Defines when the resistance will expire. See [Bonus Durations](https://github.com/massif-press/lancer-data/wiki/bonuses#duration)

## ISaveRollData

Defines parameters for the save roll required by targets of the item or action's effect.

```ts
{
    "description"?: string,
		"hase"?: string,
    "accuracy"?: number,
    "flat"?: number,
		"damage"?: IDamageData,
		"half"?: boolean,
		"bonuses"?: IBonusData[],
	}
```

### description

UI hint text. This is not mechanically handled by COMP/CON but should be used to communicate rules that cannot be automated.

### hase

One of `"hull" | "agility" | "engineering" | "systems" | "none"`. This is the stat that the target must roll against. Defaults to `none`.

### accuracy

Accuracy or Difficulty (if the value is negative) modifier for the roll. Defaults to `0`.

### flat

Flat bonus or malus (if negative) modifier for the roll. Defaults to `0`. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values)

### damage

Damage applied if the save is failed. See See [ItemDamageData](https://github.com/massif-press/lancer-data/wiki/damage-and-range#damage)

### half

If `half` is set to true, the target will take half of the final `damage` value on a successful save. Defaults to `false`.

### bonuses

One or more [Bonus](https://github.com/massif-press/lancer-data/wiki/bonuses) data objects, applied to the target if the roll is failed.

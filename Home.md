lancer-data v3 api

but in the meantime

proposed `effect` object for lancer-data v3. `bonus_status`, `save`, `resistance`, `effect_bonus`, and `bonus_damage` will be added to: 

- actions
- frame traits
- core systems
- on attack
- on hit
- on crit
- on miss

frame traits and core systems might have these new features only in their action arrays, if possible.

## EFFECT OBJECT
```js
"effect": {
	"description": string,
	"bonus_damage"?: {
		"damage"?: IDamageData,
		"override"?: boolean, // override base damange with bonus
		"frequency"?: string, // see below
		"target"?: Target, // enum, see below
		"allowed_types"?: WeaponType[],
		"allowed_sizes"?: WeaponSize[],
		"duration"?: EffectDuration // enum, see below
	},
	"effect_bonus"?: {
		"bonus"?: IBonusData,
		"duration"?: EffectDuration
	},
	"resistance"?: {
		"damage_types"?: DamageType[],
		"range_types"?: RangeType[],
		"statuses"?: string[], // status/condition IDs. Confers immunity.
		"allowed_types"?: WeaponType[],
		"allowed_sizes"?: WeaponSize[],
		"special_range"?: SpecialRange, // enum, see below
		"frequency"?: string, // see below
		"immune"?: boolean,
	},
	"save"?: {
		"hase"?: string, // enum
		"damage"?: IDamageData,
		"statuses"?: string, // status/condition ID, ignores "half"
		"half"?: boolean,
	},
	"bonus_status"?: {
		"status"?: string, // status/condition ID,
		"duration"?: EffectDuration,
	}	
}
```
`effect` can also be a string, which will default to an effect object that is only a description

[Frequency](https://github.com/massif-press/lancer-data?tab=readme-ov-file#frequency)

#### Target:
string | effect
---|---
`all` | all targets damaged in attack (default)
`first` | first target damaged in attack
`one` | one target in the attack

#### Special Range
```ts
{
  comparator: 'lt' | 'gt' | 'eq' | 'lte' | 'gte', // see below
  val: number // default 1
}
```
Special range is a string in the following format :  `{}_X`:
less than/greater than/equal to/less than or equal/greater than or equal to value X (positive int)

#### EffectDuration:
```ts
{
  duration: string, // see below
  val: number // default 1
}
```

string | effect
---|---
`scene_end` | Persists throughout the scene (default)
`turn_start` | At the start of your turn +X
`turn_end` | At the end of your turn +X
`round_start` | At the start of round +X 
`round_end` | At the start of round +X
`hit` | After the next X times you get hit
`attack` | After the next X attacks made against you (inc'l misses)
`damage` | After the next X times you take damage 
`damage_pts` | After the next X points of damage you take
`cause_hit` | After you hit an enemy X times
`cause_attack` | After you attack enemies X times (inc'l misses)
`cause_damage` | After you deal damage X times
`cause_damage_pts` | After you cause X points of damage
`use_X` | After you use the parent item X times

any X can be a positive integer. Defaults to `1` (next turn/round/hit/etc)
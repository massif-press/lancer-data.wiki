## Overview

Weapon mods in COMP/CON are Systems with an additional set of mod-specific fields that modify where and how they are applied.

Mods inherit all of the required and optional [System](https://github.com/massif-press/lancer-data/wiki/systems) fields

## Definition

`mods.json`

```ts
{
  ..., // system fields
  "allowed_types"?: WeaponType[],
  "allowed_sizes"?: WeaponSize[], // weapon sizes the mod CAN be applied to
  "restricted_types"?: WeaponType[], // weapon types the mod CAN NOT be applied to
  "restricted_sizes"?: WeaponSize[], // weapon sizes the mod CAN NOT be applied to
  "added_tags"?: ITagData[] // tags propagated to the weapon the mod is installed on
  "added_damage"?: IDamageData[] // damage added to the weapon the mod is installed on, see note
  "added_range"?: IRangeData[] // damage added to the weapon the mod is installed on, see note
}
```

## Optional Fields

### allowed_types

Weapon types the mod **can** be applied to. Overrides `restricted_types`. If this field is omitted, the mod will be allowed on all weapon types. This field is an array of `WeaponType` values, one of `"Rifle" | "Cannon" | "Launcher" | "CQB" | "Nexus" | "Melee"`

### allowed_sizes

Weapon sizes (mount requirement) the mod **can** be applied to. Overrides `restricted_sizes`. If this field is omitted, the mod will be allowed on all weapon sizes. This field is an array of `WeaponSize` values, one of `"Main" | "Heavy" | "Aux" | "Superheavy"`

### restricted_types

Weapon types the mod **cannot** be applied to. If this field is omitted, the mod will be allowed on all weapon types. This field is an array of `WeaponType` values, one of `"Rifle" | "Cannon" | "Launcher" | "CQB" | "Nexus" | "Melee"`

### restricted_sizes

Weapon sizes (mount requirement) the mod **cannot** be applied to. If this field is omitted, the mod will be allowed on all weapon sizes. This field is an array of `WeaponSize` values, one of `"Main" | "Heavy" | "Aux" | "Superheavy"`

### added_tags

An array of tags that will be added to the weapon the mod is installed on. This field is an array of `ITagData` objects, which are defined in [Tags](https://github.com/massif-press/lancer-data/wiki/tags). These tags will be removed if the mod is removed or destroyed.

### added_damage

An array of `IDamageData` objects, which are defined in [Damage](https://github.com/massif-press/lancer-data/wiki/damage). These will be added to the weapon the mod is installed on. This Damage will be removed if the mod is removed or destroyed.

If the same damage type is found on the base weapon, `added_damage` dice will be added to parent damage. For example

Parent Weapon: `2d6 Kinetic Damage`
Mod Added Damage: `1d6 Kinetic Damage`
Result: `3d6 Kinetic Damage`

If the same damage type is not found on the base weapon, `added_damage` will be appended to the parent damage. For example:

Parent Weapon: `2d6 Kinetic Damage`
Mod Added Damage: `1d6 Explosive Damage`
Result: `2d6 Kinetic Damage, 1d6 Explosive Damage`

### added_range

An array of `IRangeData` objects, which are defined in [Range](https://github.com/massif-press/lancer-data/wiki/range). These will be added to the weapon the mod is installed on. This Range will be removed if the mod is removed or destroyed.

Similarly to `added_damage`, if the same range type is found on the base weapon, `added_range` will be added to parent range, and if not, appended to the parent range. For example:

Parent Weapon: `Range 5`
Mod Added Range: `Range 2`
Result: `Range 7`

or

Parent Weapon: `Range 5`
Mod Added Range: `Threat 2`
Result: `Range 5, Threat 2`

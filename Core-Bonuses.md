## Overview
Adds additional Core Bonuses for PCs to select on level up. These must be stored under a file named `core_bonuses.json` that contains a single array of core bonus data objects.

Many of Core Bonus effects are hardcoded, which is something to keep in mind when writing LCPs that contain CORE Bonuses with unique mechanics. If the fields above can't mechanically satisfy bonus requirements you should make this explicit in the `effect` and `mounted_effect` descriptions.

## Definition
`core_bonuses.json`
```ts
[
  {
    "id": string,
    "name": string,
    "source": string,
    "effect": EffectObject | string,
    "description": string,
    "mounted_effect"?: string
    "actions"?: IActionData[],
    "bonuses"?: IBonusData[]
    "synergies"?: ISynergyData[]
    "deployables"?: IDeployableData[],
    "counters"?: ICounterData[],
    "integrated"?: string[]
    "special_equipment"?: string[]
  },
  ...
]
```
## Required Fields

### id

Internal identifier. This must be globally unique. See [Item ID Guidelines](https://github.com/massif-press/lancer-data/wiki/item-ids) for more information.

### name

The display name of the item

### source

The `source` field must match a Manufacturer ID

### effect

This may be an [EffectObject](https://github.com/massif-press/lancer-data/wiki/effect-object) or string (HTML syntax is allowed).

### description

Flavor text for Compendium and expanded item cards.  HTML syntax is allowed.

## Optional Fields

### mounted_effect

`mounted_effect` furnishes the mount prepend panel when a mount-related CORE Bonus is installed.

### actions

See [ItemActionData](https://github.com/massif-press/lancer-data/wiki/iactiondata)

### bonuses

See [ItemBonusData](https://github.com/massif-press/lancer-data/wiki/ibonusdata)

### synergies

See [ItemSynergyData](https://github.com/massif-press/lancer-data/wiki/isynergydata)

### deployables

See [ItemDeployableData](https://github.com/massif-press/lancer-data/wiki/ideployabledata)

### counters

See [ItemCounterData](https://github.com/massif-press/lancer-data/wiki/icounterdata)

### integrated

See [ItemIntegratedData](https://github.com/massif-press/lancer-data/wiki/integrated)

### special_equipment

See [ItemSpecialEquipmentData](https://github.com/massif-press/lancer-data/wiki/specialequipment)

## Example
from [lancer-data/lib/core_bonuses.json](https://github.com/massif-press/lancer-data/blob/master/lib/core_bonuses.json)
```json
  {
    "id": "cb_fomorian_frame",
    "name": "Fomorian Frame",
    "source": "IPS-N",
    "effect": "Increase your mech’s Size by one increment (e.g., from 1/2 to 1, 1 to 2, or 2 to 3) up to a maximum of 3 Size. You can’t be knocked Prone, pulled, or knocked back by smaller characters, regardless of what system or weapon causes the effect.",
    "description": "The Fomorian is an upscaled version of IPS-N’s stock template that has been adapted to meet the needs of long-haul Cosmopolitans looking for enhanced stability and robust impact protection, both micro- and macro-level.",
    "bonuses": [
      {
        "id": "size",
        "val": 1
      }
    ]
  }
```
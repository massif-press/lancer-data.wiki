## Overview
Adds additional Reserve selections in the Compendium (under "Reserves") and in the "Reserves and Bonuses" selector on the Pilot Narrative Profile. These must be stored under a file named `reserves.json` that contains a single array of reserve data objects.

A character with a reserve will always have its associated action/bonus/synergy/deployable/counter available until the player manually disables (marks "Used") or deletes the reserve item. If the reserve is marked with `consumable`, the reserve will be automatically disabled when any of the associated actions or deployables are used in the Active Mode.

## Definition
```ts
[
  {
    "id": string,
    "name": string,
    "type": "Mech" | "Tactical" | "Resource" | "Bonus",
    "label"?: string,
    "description"?: string, 
    "consumable"?: boolean 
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

### type

Dictates an item's tab group in the UI. No mechanical effect. Must be a string of  `Mech`, `Tactical`, `Resource`, or `Bonus`

## Optional Fields

### label

Alternate label for the text field in the Reserve item UI. Defaults to item `name`.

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
from [lancer-data/lib/reserves.json](https://github.com/massif-press/lancer-data/blob/master/lib/reserves.json)
```json
  {
    "id": "reserve_knowledge",
    "name": "Knowledge",
    "type": "Resource",
    "label": "Subject",
    "description": "An understanding of local history, customs, culture, or etiquette."
  },
```

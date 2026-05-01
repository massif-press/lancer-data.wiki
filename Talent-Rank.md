# Overview

Rank Data contains the synergies, actions, active effects, and talent items granted through ranks in the talent.

## Definition

```ts
IRankData: {
  "name": string,
  "description": string,
  "exclusive"?: boolean,
  "actions"?: IActionData[],
  "bonuses"?: IBonusData[]
  "synergies"?: ISynergyData[]
  "deployables"?: IDeployableData[],
  "counters"?: ICounterData[],
  "integrated"?: string[],
  "special_equipment"?: string[]
  "active_effects"?: IActiveEffects[],
}
```

## Required Fields

### name

The display name of the item

### description

Flavor text for Compendium and expanded item cards. HTML syntax is allowed.

## Optional Fields

### exclusive

The `exclusive` field determines if _only_ the `bonuses`, `deployables`, `counters`, and `integrated` equipment from the highest unlocked rank will be equipped, or _all_ unlocked ranks. For example, the system granted by Walking Armory is upgraded every rank. In C/C this is rendered by changing the granted system. Because the player is equipped with the "latest" system, based on talent rank, the `talent_items` in the Walking Armory ranks are all set to `true`.

There is not a talent like this in the core book, but if Walking Armory gave a _different_ system each rank, and a player could have all rank systems equipped at the same time, the `exclusive` fields would be set to `false`

Defaults to `false`

### actions

See [ItemActionData](https://github.com/massif-press/lancer-data/wiki/iactiondata)

### bonuses

See [ItemBonusData](https://github.com/massif-press/lancer-data/wiki/Bonuses)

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

### active_effects

See [Effect Objects](https://github.com/massif-press/lancer-data/wiki/active-effects)

# Example

from [lancer-data/lib/talents.json](https://github.com/massif-press/lancer-data/blob/master/lib/talents.json)

```json
{
  "name": "Shepherd",
  "description": "Your Drone systems gain +5 HP. Additionally, gain the <b>Shepherd Drone</b> Protocol.",
  "synergies": [
    {
      "locations": ["system"],
      "system_types": ["Drone"],
      "detail": "This Drone system gains +5 HP. As a protocol, you may move one this drone up to 4 spaces if it is within Sensors."
    }
  ],
  "actions": [
    {
      "name": "Shepherd Drone",
      "activation": "Protocol",
      "detail": "Move a drone you control up to 4 spaces if it is within Sensors."
    }
  ],
  "bonuses": [
    {
      "id": "drone_hp",
      "val": 5
    }
  ]
},
```

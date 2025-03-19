## Overview

Adds additional gear items for Pilots. Pilot Gear/Equipment is collected in one file (`pilot_gear.json`) and is differentiated by a `type` field. Pilot Gear includes:

- [Pilot Weapons](#pilot-weapons)
- [Pilot Armor](#pilot-armor)
- [Pilot Equipment](#pilot-equipment)

# Pilot Weapons
## Definition
`pilot_gear.json`
```ts
[
  {
    "id": string,
    "name": string,
    "type": "Weapon",
    "description"?: string,
    "effect"?: EffectObject | string,
    "range"?: IRangeData[],
    "damage"?: IDamageData[],
    "tags"?: ITagData[],
    "actions"?: IActionData[],
    "bonuses"?: IBonusData[], 
    "synergies"?: ISynergyData[],
    "deployables"?: IDeployableData[],
    "counters"?: ICounterData[]
  },
  ...
]
```

## Required Fields

### id

Internal identifier. This must be globally unique. See [Item ID Guidelines](https://github.com/massif-press/lancer-data/wiki/item-ids) for more information.

### name

The display name of the item.

### type

This must be the string `Weapon`, case-sensitive.

## Optional Fields

### description

Flavor text for Compendium and expanded item cards.  HTML syntax is allowed.

### effect

This may be an [EffectObject](https://github.com/massif-press/lancer-data/wiki/effect-object) or string (HTML allowed).

### range
See [Range](https://github.com/massif-press/lancer-data/wiki/range)

### damage
See [Damage](https://github.com/massif-press/lancer-data/wiki/damage)

### tags

See [Tags](https://github.com/massif-press/lancer-data/wiki/tags)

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

# Pilot Armor
## Definition
`pilot_gear.json`
```ts
[
  {
    "id": string,
    "name": string, 
    "type": "Armor",
    "description"?: string,
    "tags"?: ITagData[],
    "actions"?: IActionData[],
    "bonuses"?: IBonusData[], 
    "synergies"?: ISynergyData[],
    "deployables"?: IDeployableData[],
    "counters"?: ICounterData[]
  },
  ...
]
```

## Required Fields

### id

Internal identifier. This must be globally unique. See [Item ID Guidelines](https://github.com/massif-press/lancer-data/wiki/item-ids) for more information.

### name

The display name of the item.

### type

This must be the string `Armor`, case-sensitive.

## Optional Fields

### description

Flavor text for Compendium and expanded item cards.  HTML syntax is allowed.

### tags

See [Tags](https://github.com/massif-press/lancer-data/wiki/tags)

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


# Pilot Equipment
## Definition
`pilot_gear.json`
```ts
[
  {
    "id": string,
    "name": string, 
    "type": "Gear",
    "description"?: string,
    "tags"?: ITagData[],
    "actions"?: IActionData[],
    "bonuses"?: IBonusData[], 
    "synergies"?: ISynergyData[],
    "deployables"?: IDeployableData[],
    "counters"?: ICounterData[]
  },
  ...
]
```

## Required Fields

### id

Internal identifier. This must be globally unique. See [Item ID Guidelines](https://github.com/massif-press/lancer-data/wiki/item-ids) for more information.

### name

The display name of the item.

### type

This must be the string `Gear`, case-sensitive.

## Optional Fields

### description

Flavor text for Compendium and expanded item cards.  HTML syntax is allowed.

### tags

See [Tags](https://github.com/massif-press/lancer-data/wiki/tags)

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

# Overview

Frame data can be stored as a library in `frames.json` or in [License Collection Format](https://github.com/massif-press/lancer-data/wiki/license-collection-format).

## Definition

`frames.json`

```ts
{
  "id": string,
  "name": string,
  "source": string,
  "license_id": string,
  "license_level": number,
  "mechtype": string[],
  "description": string,
  "mounts": MountType[],
  "stats": {
    "size": number,
    "structure": number,
    "stress": number,
    "armor": number,
    "hp": number,
    "evasion": number,
    "edef": number,
    "heatcap": number,
    "repcap": number,
    "sensor_range": number,
    "tech_attack": number,
    "save": number,
    "speed": number,
    "sp": number
  },
  "traits": IFrameTraitData[],
  "core_system": ICoreSystemData,
  "specialty"?: boolean | IPrerequisite
  "variant"?: string,
  "image_url"?: string
  "y_pos"?: number, // used for vertical alignment of the mech in banner views (like in the new mech selector)
},
```

## Required Fields

### id

Internal identifier. This must be globally unique. See [Item ID Guidelines](https://github.com/massif-press/lancer-data/wiki/item-ids) for more information.

### name

The display name of the item

### source

The `source` field must match a Manufacturer ID.

### license_id

This is **only** required if `variant = true`. This links a variant frame to the main license frame. This must match the `id` of the target frame.

### license_level

The `license_level` represents the license level of at which the equipment is unlocked for use. This is a value from 0-3, with 0 being available to all PCs at LL0.

### mechtype

An array of one or more strings denoting mech type. This is a UI element/player hint that does not have a mechanical effect, though at least one is required.

### description

Flavor text for Compendium and expanded item cards. HTML syntax is allowed.

### mounts

An array of one or more MounType strings:

#### MountType

| String       | Description      |
| ------------ | ---------------- |
| `Main`       | Main Mount       |
| `Heavy`      | Heavy Mount      |
| `Aux/Aux`    | Aux/Aux Mount    |
| `Aux`        | Aux Mount        |
| `Main/Aux`   | Main/Aux Mount   |
| `Flex`       | Flex Mount       |
| `Integrated` | Integrated Mount |

### stats

All stats must be positive integers, with the exception of `size`.

Frame sizes can be any positive integer or **0.5**, which will be correctly rendered as 1/2 in the app. No other fractional size is recognized. All other number values must be integers.

### traits

An array of one or more IFrameTraitData:

#### IFrameTraitData

```ts
{
  "name": string,
  "description": string,
  "use"?: 'Turn' | 'Next Turn' | 'Round' | 'Next Round' | 'Scene' | 'Encounter' | 'Mission',
  "actions"?: IActionData[],
  "bonuses"?: IBonusData[]
  "synergies"?: ISynergyData[]
  "deployables"?: IDeployableData[],
  "counters"?: ICounterData[],
  "integrated"?: string[]
  "special_equipment"?: string[]
},
```

`description` supports HTML syntax

Including a `use` value will give it a button in the Player Active Mode that will appear on the Active Sheet as well as in the "Other" Action Menu. This will log the action and prevent its reuse (until the specified step). `Scene` and `Encounter` are handled the same. Any other value will cause the button to render and the trait usage to be logged, but will not disable the button on use.

### core_system

## ICoreSystemData

```ts
{
  "name": string,
  "active_name": string,
  "active_effect": string,
  "activation": ActivationType,
  "description"?: string,
  "deactivation"?: ActivationType,
  "use"?: 'Round' | 'Next Round' | 'Scene' | 'Encounter' | 'Mission',
  "active_actions"?: IActionData[],
  "active_bonuses"?: IBonusData[],
  "active_synergies"?: ISynergyData[],
  "passive_name"?: string,
  "passive_effect"?: string,
  "passive_actions"?: IActionData[],
  "passive_bonuses"?: IActionData[],
  "passive_synergies": ISynergyData[],
  "deployables"?: IDeployableData[],
  "counters"?: ICounterData[],
  "integrated"?: string[]
  "special_equipment"?: string[]
  "tags"?: ITagData[]
}
```

The `use` value in the CORE System data relates to how long the `active_effect` text is shown as part of the CORE Power Engaged UI element. For example, if set to `Next Round`, the CORE Power Engaged UI element will disappear after the player ends the round **after** the round in which the player activated the system. If set to `Mission`, it will only disappear after the player presses the confirmation button on the End Mission modal. If there is no `use` value, the CORE System remains activated for the remainder of the mission, or until the `deactivation` action is taken, whichever comes first.

`active_actions`, `active_bonuses`, and `active_synergies` are only available from when the CORE System is activated (action type dictated by the`activation` value) until it is deactivated (`deactivation` action type) or the`use` condition is met, as described above.

`passive_actions`, `passive_bonuses`, and `passive_synergies`, on the other hand, persist as if they were granted by normally installed systems.

### specialty

The `specialty` field is used to denote nonstandard, frameless licenses in homebrew, expansions, etc. This may take a boolean that, if true, will hide the associated frame and mark the license with a "Specialty" flag, but may also take an IPrerequisite object:

```ts
{
  "source": string,
  "min_rank": number
  "cumulative"?: boolean
}
```

Where `source` is a Manufacturer ID and `min_rank` indicates the minimum rank of one of that Manufacturer's licenses the Pilot must have unlocked to get access to this license.
If the `cumulative` flag is set, the Pilot must have at least a `min_rank` of that manufacturer's licenses, similar to how CORE Bonuses are gated.

For further information, see Kai Tave's "Field Guide to Suldan" supplement.

### variant

The name of the frame for which this item is a variant

### img_url

A remotely hosted image URL for default frame artwork.

### y_pos

A vertical offset for frame artwork in COMP/CON's frame banner UI

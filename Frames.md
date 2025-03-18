# Frames (frames.json)

```ts
{
  "id": string,
  "license_level": number, // set to zero for this item to be available to a LL0 character
  "license_id": string, // reference to the Frame id of the associated license; used to link variant frames to the main license
  "variant": string, // optional; name of the main frame license for which this frame is a variant
  "source": string, // must be the same as the Manufacturer ID to sort correctly
  "name": string,
  "mechtype": string[], // can be customized
  "specialty": boolean | IPrerequisite // see below
  "description": string, // v-html
  "mounts": MountType[],
  "stats": {
    "size": number, // see note below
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
  "image_url"?: string
  "y_pos"?: number, // used for vertical alignment of the mech in banner views (like in the new mech selector)
},
```

Frame sizes can be any integer or **0.5**, which will be correctly rendered as 1/2 in the app. No other fractional size is recognized. All other number values must be integers.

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

## IFrameTraitData

```ts
{
  "name": string,
  "description": string, // v-html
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

Including a `use` value will give it a button in the Player Active Mode that will appear on the Active Sheet as well as in the "Other" Action Menu. This will log the action and prevent its reuse (until the specified step). `Scene` and `Encounter` are handled the same. Any other value will cause the button to render and the trait usage to be logged, but will not disable the button on use.

## ICoreSystemData

```ts
{
  "name": string,
  "active_name": string,
  "active_effect": string, // v-html
  "activation": ActivationType,
  "description"?: string, // v-html
  "deactivation"?: ActivationType,
  "use"?: 'Round' | 'Next Round' | 'Scene' | 'Encounter' | 'Mission',
  "active_actions"?: IActionData[],
  "active_bonuses"?: IBonusData[],
  "active_synergies"?: ISynergyData[],
  "passive_name"?: string,
  "passive_effect"?: string, // v-html,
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

`active_actions`, `active_bonuses, and `active_synergies`are only available from when the CORE System is activated (action type dictated by the`activation` value) until it is deactivated (`deactivation`action type) or the`use` condition is met, as described above.

`passive_actions`, `passive_bonuses`, and `passive_synergies`, on the other hand, persist as if they were granted by normally installed systems.
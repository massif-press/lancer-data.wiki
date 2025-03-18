# Deployables

Deployables encompass anything that can and should be tracked in the Player's Deployable Tracker, specifically Deployable and Drone-tagged equipment. The `deployables` field takes an array of the `IDeployableData` object as follows:

```ts
"deployables": IDeployableData[]
```

IDeployableData (note that this does not have an `id` field, this is generated unique per instance):

```ts
{
  "name": string
  "type" string // this is for UI furnishing only
  "detail": string
  "size": number // not required for Mines
  "activation"?: ActivationType,
  "deactivation"?: ActivationType,
  "recall"?: ActivationType,
  "redeploy"?: ActivationType,
  "instances"?: number,
  "cost"?: number
  "armor"?: number,
  "hp"?: number,
  "evasion"?: number,
  "edef"?: number,
  "heatcap"?: number,
  "repcap"?: number,
  "sensor_range"?: number,
  "tech_attack"?: number,
  "save"?: number,
  "speed"?: number,
  "pilot"?: boolean,
  "mech"?: boolean,
  "actions"?: IActionData[],
  "bonuses"?: IBonusData[]
  "synergies"?: ISynergyData[],
  "counters"?: ICounterData[],
  "tags"?: ITagData[],
}
```

Deployables will automatically generate a Deploy action on their parent item. Deployables without an `activation` value will default to a Quick action.
By default, deployables have an `instances` value of `1`, which is how many copies of the deployable are spawned per activation.

Note that most of these fields are optional, but their inclusion will cause the relevant UI features to render.

Actions, Bonuses, and Synergies on the Deployable will only be active/available only for as long as the Deployable is deployed.

Counters will only be available in the body of the Deployable UI element, and will be removed when the deployable is removed or destroyed.

A `recall` value will generate a recall action, removing the deployable from the user's Deployables list and refunding the system the `cost` value in charges. `deactivation` does the same as `recall` but does not refund the charge cost.

A `redeploy` value will generate a redeploy action.

`cost` will deduct its value from the parent system's limited item uses, if it is a limited-tagged item. If `cost` is omitted and the item is limited, `cost` will be automatically set to `1`

`tags` in the context of a deployable, are for the deployed equipment only, and not the governing system.

`pilot` and `mech` refer to this item's deployment action availability. `pilot` deployables are available when the pilot is **unmounted** and vice versa. If neither are provided, deployables are by default available only when **mounted**
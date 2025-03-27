## Overview

Deployables encompass anything that can and should be tracked in the Player's Active Mode deployable tracker, specifically Deployable and Drone-tagged equipment, but also includes Mines and other items that are not tracked in the deployable tracker.

IDeployableData (note that this does not have an `id` field, this is generated unique per instance):

## Definition

```ts
{
  "name": string,
  "type": "Deployable" | "Drone" | "Mine" | "Other",
  "detail": string,
  "activation"?: ActivationType,
  "deactivation"?: ActivationType,
  "recall"?: ActivationType,
  "redeploy"?: ActivationType,
  "instances"?: number,
  "cost"?: number
  "size"?: number,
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

## Required Fields

### name

### type

### detail

### Optional Fields

### activation

Generates a Deploy action of [ActivationType](https://github.com/massif-press/lancer-data/wiki/iactiondata#ActivationType) on the parent item. Using this action generates new deployable instances. Defaults to `quick_action`.

### deactivation

Generates a Deactivation action of [ActivationType](https://github.com/massif-press/lancer-data/wiki/iactiondata#ActivationType) on the deployable. Using this action deletes the deployable instance.

### recall

Generates a Recall action of [ActivationType](https://github.com/massif-press/lancer-data/wiki/iactiondata#ActivationType) on the parent item. Using this action deletes the deployable instance, but unlike deactivation, it refunds the system the `cost` value in charges.

### redeploy

Generates a Redeploy action of [ActivationType](https://github.com/massif-press/lancer-data/wiki/iactiondata#ActivationType) on the deployable. This action becomes available if the deployable has been **recalled**. Using this action generates a new deployable instance but does not incur any `cost`.

### instances

Determines how many copies of this deployable are created on deployment. Defaults to `1`.

### cost

`cost` will deduct its value from the parent system's limited item uses, if it is a limited-tagged item. If `cost` is omitted and the item is limited, `cost` defaults to `1`.

### size

Deployable size value. Defaults to `0.5` if `type = "Drone"`.

### armor

Deployable amor value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values). Defaults to 0.

### hp

Deployable amor value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values). Defaults to 10 if `type = "drone"`, or based on `size` if `type = "deployable`":

| size | default value |
| ---- | ------------- |
| 0.5  | 10            |
| 1    | 20            |
| 2    | 30            |
| 3+   | 40            |

### evasion

Deployable evasion value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values). Defaults to 10 if `type = "drone"` or 5 if `type = "mine"`.

### edef

Deployable amor value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values). Defaults to 0, or 8 if `type = "mine"`.

### heatcap

Deployable heatcap value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values).

Deployables without a heatcap will take all heat damage as Energy damage.

### repcap

Deployable repcap value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values).

### sensor_range

Deployable sensor range value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values).

### tech_attack

Deployable tech attack value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values).

### save

Deployable save value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values).

### speed

Deployable save value. Can be a [Special Value](https://github.com/massif-press/lancer-data/wiki/bonuses#special-values).

### pilot

Marks this deployable as pilot-only and will only allow the deployment action when the pilot is **unmounted**. This defaults to `false`.

### mech

Marks this deployable as mech-only and will only allow the deployment action when the pilot is **mounted**. This defaults to `true`.

### actions

Only available when the deployable is deployed.

See [ItemActionData](https://github.com/massif-press/lancer-data/wiki/iactiondata)

### bonuses

Only active when the deployable is deployed.

See [ItemBonusData](https://github.com/massif-press/lancer-data/wiki/Bonuses)

### synergies

Only active when the deployable is deployed.

See [ItemSynergyData](https://github.com/massif-press/lancer-data/wiki/isynergydata)

### deployables

Only available when the deployable is deployed. Deployables issued from other deployables are injected into the owning PC/NPC's deployable trackers and are unable to nest (eg. you cannot recall a deployable to another deployable, the action will recall to the owning PC/NPC).

See [ItemDeployableData](https://github.com/massif-press/lancer-data/wiki/ideployabledata)

### counters

Counters will only be available in the body of the Deployable UI element, and will be removed when the deployable is removed or destroyed.

See [ItemCounterData](https://github.com/massif-press/lancer-data/wiki/icounterdata)

### tags

`tags` in the context of a deployable are for the deployed equipment only, and not the governing system.

See [Tags](https://github.com/massif-press/lancer-data/wiki/tags)

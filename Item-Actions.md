# Item Actions

Base and Downtime actions are supplied through `actions.json`, and can be expanded in LCP content as shown in the Actions section above.

Actions encompass any distinct move a player can make -- mostly this will be system activations, and also Reactions and Protocols granted from Systems, Traits, Talents, etc. This also includes Invasion options. These add to or modify player actions in the Active Mode, and also furnish various UI elements. Items that can take an `actions` field include: `CORE Bonuses`, `Frame Traits`, `CORE Powers`, `Talent Ranks`, `Weapons`, and `Systems`:

```ts
"actions": IActionData[]
```

`IActionData` is not differentiated in the code, but many action types have different required fields. The generic data object is as follows:

```ts
{
  "name"?: string,
  "activation": ActivationType,
  "detail": string, // v-html
  "cost"?: number
  "pilot"?: boolean
  "synergy_locations"?: string[]
  "tech_attack"?: boolean
  "log"?: string[]
}
```

If not given a `name` field, the Item Action button will be titled "Activate ITEM NAME"

`cost` will deduct its value from the parent system's limited item uses, if it is a limited-tagged item. If `cost` is omitted and the item is limited, `cost` will be automatically set to `1`

`pilot` actions will only be available in Active Mode when a character is UNMOUNTED

`synergy_locations` will cause Synergies to be collected and displayed for that location on the item's generated Active Mode action panel, eg. by adding the synergy location `'ram'` to an action, synergies that would display on the Ram Quick Action panel will _also_ show up on your action.

`log` is an optional string array of flavor text that will be shown when a player commits an action. If omitted, it will only display `ACTIVATION CONFIRMED.`

### Protocols

Protocols are distinct from Free Actions only in that C/C will collect them separately for the purposes of checking if they're the first used action(s) on a turn.

### Charges

Charge-style equipment is usually broken into two possible actions (throw grenade/deploy mine) and should be rendered as follows:

```ts
"actions": [
  {
    "name": "my grenade",
    "activation": "Quick",
    "range"?: IRangeData[],
    "damage"?: IDamageData[],
    "detail": "equipment details, which can be distinct from the item effect, if desired",
    "cost": 1
  },
],
"deployables": [
  {
    "name": "my mine",
    "type": "Mine"  // this is for UI furnishing only
    "range"?: IRangeData[],
    "damage"?: IDamageData[],
    "activation": "Quick",
    "detail": "equipment details, which can be distinct from the item effect, if desired"
    "cost": 1
  }
]
```

Note that they are just fundamentally regular actions with a few additional fields. `range` and `damage` will be rendered in the UI but will not be considered when applying bonuses.

### Quick/Full Tech

These Actions will populate the Tech Attack Active Mode menu, instead of the Quick/Full Action menus

### Invade

"Invade" Actions add to the Active Mode Tech Attack Invade options, rather than creating a new menu item (unlike Quick/Full Tech)

### Reactions

Reactions take an additional set of mandatory fields: `frequency` (how often the Reaction can be used, see below), and `trigger`. It may also take an optional `init` string to describe any preconditions that must be true for the reaction to be used (eg. Valiant Aid requiring the Exemplar's Mark).

```ts
{
  "name": string,
  "activation": "Reaction",
  "frequency": string, // see below
  "init"?: string, // v-html
  "trigger": string, // v-html
  "detail": string // v-html
}
```

## ActivationType

| String       | Description                                    |
| ------------ | ---------------------------------------------- |
| `Free`       | Free Action                                    |
| `Protocol`   | Protocol                                       |
| `Quick`      | Quick Action                                   |
| `Full`       | Full Action                                    |
| `Invade`     | Invasion Option                                |
| `Full Tech`  | Full Tech Action                               |
| `Quick Tech` | Quick Tech Action                              |
| `Reaction`   | Reaction                                       |
| `Other`      | Other/Unsorted Action (Counted as Free Action) |

## Frequency

The `frequency` field is not an enum but does evaluate some magic strings for Active Mode. They are as follows:

| template string | definition                                                                                                                 |
| --------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `Unlimited`     | Never prohibit this Action from being used as a Reaction                                                                   |
| `X/round`       | Action may only be used once per Player turn as a Reaction                                                                 |
| `X/scene`       | Action may only be used once per Active Mode Encounter (ie, a 'Start Combat' click) as a Reaction                          |
| `X/encounter`   | Same behavior as `X/scene`                                                                                                 |
| `X/mission`     | Action may only be used once per Active Mode Mission (ie. between a 'Start Mission' and 'End Mission' click) as a Reaction |

X must be a positive integer.

anything else will appear in the UI on the "Frequency" line but will be treated as if it were `Unlimited`

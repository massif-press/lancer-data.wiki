# Actions (actions.json)

Actions in `actions.json` define the basic actions every player has access to in Active Mode (for both Combat and Downtime).

```ts
{
  "id": string,
  "name": string,
  "detail": string, // v-html
  "activation": ActivationType,
  "terse"?: string, // terse text used in the action menu. The fewer characters the better.
  "pilot"?: boolean
  "mech"?: boolean
  "synergy_locations"?: string[]
  "confirm"?: string[]
  "log"?: string
  "ignore_used"?: boolean
  "heat_cost"?: number
}
```

Actions marked with `pilot` are available when the character is UNMOUNTED.

Actions marked with `mech` are available when the character is MOUNTED.

Actions marked with neither `mech` nor `pilot` are defaulted to `mech` only.

`synergy_locations` will cause Synergies to be collected and displayed for that location on the action's Active Mode action panel, eg. by adding the synergy location `'ram'` to an action, synergies that would display on the Ram Quick Action panel will _also_ show up on your action.

`confirm` is an optional string array of flavor text that will be shown in the UI when a player commits the action. If omitted, it will only display `ACTIVATION CONFIRMED.`

`log` is an optional string that will be written to the pilot's combat log when the player commits the action.

`ignore_used` will prevent the action from ever being marked as "used" in Active Mode.

C/C will try to calculate the heat cost of item actions based on item tags, but this can be overridden with the `heat_cost` field. For items that have a heat tag and multiple associated actions but only one that incurs the heat cost (such as the Saladin's Support Shield), the `heat_cost` for the non-heat-incurring action can be set to `0`

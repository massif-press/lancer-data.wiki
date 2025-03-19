## Overview
Actions in `actions.json` define the basic actions every player has access to in Active Mode (for both Combat and Downtime).

## Definition
`actions.json`
```ts
[
  {
    "id": string,
    "name": string,
    "detail": string,
    "activation": ActivationType,
    "terse"?: string,
    "pilot"?: boolean
    "mech"?: boolean
    "synergy_locations"?: string[]
    "ignore_used"?: boolean
    "heat_cost"?: number
  },
  ...
]
```

## Required Fields

### id

Internal identifier. This must be globally unique. See [Item ID Guidelines](https://github.com/massif-press/lancer-data/wiki/item-ids) for more information.

### name

The display name of the action.

### description

Detail and rules text for the action.  HTML syntax is allowed.

### activation

See [ActivationType](https://github.com/massif-press/lancer-data/wiki/activationtype)

## Optional Fields

### terse

A short description of the action for use in condensed UI elements. The shorter the better.

### pilot

Actions marked with `pilot` are available when the character is UNMOUNTED. Defaults to `false`

### mech

Actions marked with `mech` are available when the character is MOUNTED. Defaults to `true`. Actions may be marked _both_ pilot _and_ mech.

### synergy_locations

`synergy_locations` will cause [Synergies](https://github.com/massif-press/lancer-data/wiki/isynergydata) to be collected and displayed for that location on the action's Active Mode action panel, eg. by adding the synergy location `'ram'` to an action, synergies that would display on the Ram Quick Action panel will _also_ show up on your action.

### ignore_used

`ignore_used` will prevent the action from ever being marked as "used" in Active Mode.


### heat_cost

C/C will try to calculate the heat cost of item actions based on item tags, but this can be overridden with the `heat_cost` field. For items that have a heat tag and multiple associated actions but only one that incurs the heat cost (such as the Saladin's Support Shield), the `heat_cost` for the non-heat-incurring action can be set to `0`

## Example
from [lancer-data/lib/actions.json](https://github.com/massif-press/lancer-data/blob/master/lib/actions.json)
```
  {
    "id": "act_hide",
    "name": "Hide",
    "activation": "Quick",
    "terse": "Obscure the position of your mech, becoming HIDDEN and unable to be identified, precisely located, or be targeted directly by attacks or hostile actions",
    "detail": "When you HIDE, you obscure the position of your mech in order to reposition, avoid incoming fire, repair, or ambush.<br>To HIDE, you must not be ENGAGED and you must either be outside of any enemies’ line of sight, obscured by sufficient cover, or invisible. If you HIDE while meeting one of these criteria, you gain the HIDDEN status.<br>Hard cover is sufficient to HIDE as long as it is large enough to totally conceal you, but soft cover is only sufficient if you are completely inside an area or zone that grants soft cover – many systems and talents that grant soft cover or plain old obscurement just don’t provide enough to hide behind!<br>If you are INVISIBLE, you can always HIDE, regardless of cover, unless you’re ENGAGED.<br>The exact location of HIDDEN targets cannot be identified and they cannot be targeted directly by attacks or hostile actions, but they can still be hit by attacks that affect an area. Although NPCs cannot perfectly locate a HIDDEN character, they might still know an approximate location. Thus, an NPC could flush an area with a flamethrower even if they don’t know exactly where a HIDDEN player is lurking.<br>Additionally, other characters ignore engagement with you while you are HIDDEN – it’s assumed you’re trying to stay stealthy.<br>You cease to be HIDDEN if you make an attack (melee, ranged, or tech) or if your mech takes a hostile action (such as forcing a target to make a save). Using BOOST or taking reactions with your mech also causes you to lose HIDDEN. Other actions can be taken as normal.<br>You also immediately lose HIDDEN if your cover disappears or is destroyed, or if you lose cover due to line of sight (e.g., if a mech jumps over a wall and can now draw unbroken line of sight to you). If you’re hiding while INVISIBLE, you lose HIDDEN when you cease to be INVISIBLE unless you are in cover.",
    "mech": true,
    "pilot": true,
    "synergy_locations": ["hide"]
  },
```
## Overview

Adds additional Pilot Talents for PCs to select on level up. These must be stored under a file named `talents.json` that contains a single array of talent data objects.

The talent object collects the general detail about a Pilot Talent and serves as a container for `IRankData`, which contains the Talent mechanics. Currently, only Talents with three (and exactly three) ranks are supported.

## Definition

`talents.json`

```ts
[
  {
    "id": string,
    "name": string,
    "description": string,
    "ranks": IRankData[]
    "icon_svg"?: string,
    "icon_url"?: string,
    "terse"?: string,
  },
  ...
]
```

## Required Fields

### id

Internal identifier. This must be globally unique. See [Item ID Guidelines](https://github.com/massif-press/lancer-data/wiki/item-ids) for more information.

### name

The display name of the item

### description

Flavor text for Compendium and expanded item cards. HTML syntax is allowed.

### ranks

An array of three (3) [IRankData objects](#irankdata)

## Optional Fields

### icon_svg

Raw inline SVG for use as the talent icon. SVG data will be [purified](https://github.com/cure53/DOMPurify).

### icon_url

If `icon_svg` is missing, COMP/CON will attempt to load SVG data at the icon url (also [purified](https://github.com/cure53/DOMPurify). This is to preserve backwards compatibility, `icon_svg` is **strongly preferred**.

If `icon_svg` and `icon_url` are missing, COMP/CON will use a generic talent icon.

### terse

A short description of the talent for use in condensed UI elements. The shorter the better.

# IRankData

IRankData contains the synergies, actions, and talent items granted through ranks in the talent.

## Definition

```ts
{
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

## Example

from [lancer-data/lib/talents.json](https://github.com/massif-press/lancer-data/blob/master/lib/talents.json)

```json
  {
    "id": "t_ace",
    "name": "Ace",
    "icon": "ACE",
    "terse": "Improve your flight systems for rapid repositioning and extreme mobility",
    "description": "Every pilot brags about their actions; occasionally, some even have the reputation to back it up. Harmonious Domesticity is one of these pilots. As an ace, they aren’t just ranked among the most qualified of pilots – they’re among the most qualified of lancers.<br>Whether you’re a talented rookie or a grizzled veteran, you’re one of these aces. Your skills as a pilot are notorious enough that your callsign is known throughout the system.",
    "ranks": [
      {
        "name": "Acrobatics",
        "description": "While flying, you get the following benefits:<ul><li>You make all Agility checks and saves with +1 Accuracy.</li><li>Any time an attack misses you, you may fly up to 2 spaces in any direction as a reaction.</li></ul>",
        "synergies": [
          {
            "locations": ["agility, active_effects"],
            "detail": "Make all Agility checks and saves with +1 Accuracy."
          }
        ],
        "actions": [
          {
            "name": "Acrobatics",
            "activation": "Reaction",
            "trigger": "Any time an attack misses you.",
            "detail": "You may fly up to 2 spaces in any direction."
          }
        ]
      },
      {
        "name": "Afterburners",
        "description": "When you Boost while flying, you may move an additional 1d6 spaces, but take heat equal to half that amount.",
        "synergies": [
          {
            "locations": ["boost"],
            "detail": "When you Boost while flying, you may move an additional 1d6 spaces, but take heat equal to half that amount."
          }
        ]
      },
      {
        "name": "Supersonic",
        "description": "As a quick action on your turn, you may <b>spin up your thrusters</b>. If you end your turn flying, you may nominate a character within a Range equal to your Speed and within line of sight, and gain the <b>Supersonic</b> Reaction.",
        "actions": [
          {
            "name": "Spin Up Thrusters",
            "activation": "Quick",
            "detail": "As a quick action on your turn, you may spin up your thrusters. If you end your turn flying, you may nominate a character within a Range equal to your Speed and within line of sight, and gain the Supersonic reaction."
          },
          {
            "name": "Supersonic",
            "activation": "Reaction",
            "frequency": "1/round",
            "init": "Requires activation of the <b>Spin Up Thrusters</b> quick action on your turn. If you end your turn flying, you may nominate a character within a Range equal to your Speed and within line of sight, you may use this reaction.",
            "trigger": "Your target’s turn ends.",
            "detail": "You fly to a space free and adjacent to them. There must be a path to do so but you can move even if the nominated character is no longer within your movement range or line of sight. This ignores engagement and does not provoke reactions."
          }
        ]
      }
    ]
  },
```

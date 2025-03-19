## Overview
Adds additional user-selectable PC Backgrounds. These must be stored under a file named `backgrounds.json` that contains a single array of background data objects:

## Definition
`backgrounds.json`
```ts
[
  {
    "id": string,
    "name": string,
    "description": string, 
    "skills"?: string[]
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

Flavor text for Compendium and expanded item cards.

## Optional Fields

### skills

The `skills` field is an optional array of skill IDs from `skills.json`, used to present example skill triggers for a background. When creating a character, a user may choose to have C/C auto-populate the pilot with 1 point in each of the example skill triggers.
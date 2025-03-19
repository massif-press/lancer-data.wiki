## Overview
Adds additional Statuses and Conditions. These must be stored under a file named `statuses.json` that contains a single array of status data objects.

Once added, statuses/conditions can be referenced by ID for use in [Resistances](#) [Bonus Damage](#) [Saving Throw Data](#) ["On-X" Effects](#) and so on.

```ts
  {
    "name": string,
    "type": "Status" | "Condition",
    "effects": string // v-html
    "terse"?: string, // prefer fewest characters
    "icon_svg": string
    "icon_url": string
    "exclusive"?: "Mech" | "Pilot",
  },
```
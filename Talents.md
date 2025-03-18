# Talents (talents.json)

The talent object collects the general detail about a Pilot Talent and serves as a container for `IRankData`, which contains the Talent mechanics:

```ts
{
  "id": string,
  "name": string,
  "description": string, // v-html
  "ranks": IRankData[]
  "icon_url"?: string // Must be .svg
  "terse"?: string, // terse text used in short descriptions. The fewer characters the better
}
```

Use `icon_url` if you're adding new Talents in an LCP, otherwise the talent will be given a "generic Talent" icon.

Currently, only Talents with three (and exactly three) ranks have been tested. More or less _should_ work properly, but there's always the chance it breaks something. If this is the case with your LCP, please open a ticket.

## IRankData

IRankData contains the synergies, actions, and talent items granted through ranks in the talent:

```ts
{
  "name": string,
  "description": string, // v-html
  "exclusive"?: boolean // see below
  "actions"?: IActionData[],
  "bonuses"?: IBonusData[]
  "synergies"?: ISynergyData[]
  "deployables"?: IDeployableData[],
  "counters"?: ICounterData[],
  "integrated"?: string[]
}
```

The `exclusive` field determines if _only_ the `bonuses`, `deployables`, `counters`, and `integrated` equipment from the highest unlocked rank will be equipped, or _all_ unlocked ranks. For example, the system granted by Walking Armory is upgraded every rank. In C/C this is rendered by changing the granted system. Because the player is equipped with the "latest" system, based on talent rank, the `talent_items` in the Walking Armory ranks are all set to `true`.

There is not a talent like this in the core book, but if Walking Armory gave a _different_ system each rank, and a player could have all rank systems equipped at the same time, the `exclusive` fields would be set to `false`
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
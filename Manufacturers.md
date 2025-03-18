# Manufacturers (manufacturers.json)

Any homebrew content from a new manufacturer requires a manufacturer item in `manufacturers.json`. Please take note of the Manufacturer ID detail below:

```ts
{
  "id": string, // see note below
  "name": string,
  "logo": string, // see note below
  "logo_url": string,
  "light": string, // hex color code
  "dark": string, // hex color code
  "quote": string // v-html
},
```

The `light` color will be used for UI themes that use the 'light' base (such as GMS Default) and the `dark` color will be used for UI themes that use the 'dark' base (such as MSMC Solarized).

The `logo` field is used for core LANCER manufacturer logos, when building your own LCPs, supply a url for a logo image (.svg is strongly encouraged) via `logo_url`

## Manufacturer ID

The manufacturer ID should be acronym/abbreviated form of the manufacturer name (eg. GMS for General Massive Systems). This is often used in `Source` fields for licensed equipment. When making your own LCPs, take care to choose a unique manufacturer ID for homebrew manufacturers.

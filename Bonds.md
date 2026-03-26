## Overview

Bonds are special narrative PC rules introduced in the Karrakin Trade Baronies supplement. Bond UI will not be shown unless the Karrakin Trade Baronies LCP is installed and activated.

If KTB is installed, additional bonds and extra/standalone bond powers can be added by other content packs. Extra bond powers can be added via a `bond_powers.json` file, described below

### Definition

`bonds.json`

```ts
IBondData: {
  "id": string,
  "name": string,
  "major_ideals": string[],
  "minor_ideals": string[],
  "questions": IQuestionData[],
  "powers": IBondPowerData[]
}
```

#### Extra Bond Powers
`bond_powers.json`

```ts 
[
 ...IBondPowerData[]
]
```

These follow the same format as the [powers](#powers) section described below, but require an additional `origin` field that much **match exactly** a Bond ID. Extra powers not assigned to a Bond will not be selectable by the user and unassociated/universal powers are not a planned feature at this time.

## Required Fields

### id

Internal identifier. This must be globally unique. See [Item ID Guidelines](https://github.com/massif-press/lancer-data/wiki/item-ids) for more information.

### name

The display name of the bond.

### major_ideals

An array of strings representing the major ideals associated with this bond. Typically an array of 2-5 items.

### minor_ideals

An array of strings representing the minor ideals associated with this bond. Typically an array of 2-5 items.

### questions

An array of `IQuestionData` objects representing the PC-answerable questions associated with this bond.

```ts
IQuestionData: {
  "question": string,
  "options": string[]
}
```

`question` is the text of the question. HTML syntax is allowed.

`options` is an array of strings representing the suggested answers to the question. HTML syntax is allowed.

### powers

An array of `IBondPowerData` objects representing the special powers granted by this bond.

```ts
IBondPowerData: {
  "name": string,
  "description": string
  "frequency"?: string,
  "prerequisite"?: string,
  "veteran"?: boolean,
  "master"?: boolean
  "origin"?: string,
  }
```

#### name

The display name of the bond power.

#### description

Rules text for the bond power. HTML syntax is allowed.

#### frequency

(Optional) The frequency with which this bond power can be used. See [Frequency](https://github.com/massif-press/lancer-data/wiki/active-effects#frequency).

#### prerequisite

(Optional) A description of any prerequisites for this bond power. HTML syntax is allowed.

#### veteran

(Optional) If `true`, this bond power is only available to PCs at Veteran status.

#### master

(Optional) If `true`, this bond power is only available to PCs at Master status.

#### origin

See [Extra Bond Powers](#Extra-Bond-Powers). This field can be omitted unless powers are defined outside of Bond parents in a `bond_powers.json` file

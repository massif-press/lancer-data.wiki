## Overview

Eidolon creation is **only** available if the No Room For a Wallflower GM LCP is installed and activated.

Eidolon layers are collected in an `eidolon_layers.json`, consisting of an array of `IEidolonLayerData`:

```js
{
  "id": string;
  "name": string;
  "appearance": string;
  "hints": string;
  "rules": string;
  "features": INpcFeatureData[];
  "shards": IEidolonShardData;
}
```

Shards are collected in a single object with the following properties:

```js
//IEidolonShardData
{
  "count": number | string | number[];
  "detail": string;
  "features": INpcFeatureData[];
  "tier"?: number;
}
```

`count` represents how many shards are spawned per layer. If this is an array, the array index corresponds to Eidolon tier. If it is a single integer, it is treated as an array of [N,N,N].

Count may also be a string of `hostile_characters`, which will generate shards based on the number of PCs in the encounter.

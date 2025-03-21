


# NPC 
#### IBonusData
NPC Bonus data is structured as follows:
```js
{
  "id": string,
  "val": string | number
  "overwrite"?: boolean
}
```
The default behavior of bonuses is to add `val` to the linked NPC property based on ID. Settings the `overwrite` flag will overwrite any value as well as any other bonus. NPCs do not currently use the `replace` flag.

The NPC-applicable bonuses are as follows:
| ID                | Details                                                   | Values                                    |
|-------------------|-----------------------------------------------------------|-------------------------------------------|
| `immunity`        | Gain immunity to damage type or status effect             | DamageType, Status, Condition, or `crits` |
| `resistance`      | Gain resistance to damage type                            | DamageType, `melee`, or `allDamage        |
| `deploy_count`    | Gain an additional deployable created per `deploy` action | integer                                   |
| `hp`              | Add HP                                                    | integer or [int, int, int]                |
| `armor`           | Add Armor                                                 | integer or [int, int, int]                |
| `structure`       | Add Structure                                             | integer or [int, int, int]                |
| `stress`          | Add Reactor Stress                                        | integer or [int, int, int]                |
| `heatcap`         | Add Heat Capacity                                         | integer or [int, int, int]                |
| `repcap`          | Add Repair Capacity                                       | integer or [int, int, int]                |
| `speed`           | Add Speed                                                 | integer or [int, int, int]                |
| `evasion`         | Add Evasion                                               | integer or [int, int, int]                |
| `edef`            | Add E-Defense                                             | integer or [int, int, int]                |
| `sensor`          | Add Sensor Range                                          | integer or [int, int, int]                |
| `attack`          | Add Attack Bonus                                          | integer or [int, int, int]                |
| `tech_attack`     | Add Tech Attack                                           | integer or [int, int, int]                |
| `size`            | Add Size                                                  | integer or [int, int, int]                |
| `sizes`           | Add NPC creation size choice                              | size[] or [size[], size[], size[]]        |
| `activations`     | Add Activations per round                                 | integer or [int, int, int]                |
| `activations_pct` | Gain **additional** activation per round at PC count X    | integer                                   |
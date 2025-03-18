# Bonuses

```ts
{
  "id": string,
  "val": string | number
  "damage_types"?: DamageType[]
  "range_types"?: RangeType[]
  "weapon_types"?: WeaponType[]
  "weapon_sizes"?: WeaponSize[]
  "overwrite"?: boolean
  "replace"?: boolean
}
```

Bonuses are collected and added **to the pilot**, meaning that they will persist as long as the item granting the bonus is equipped or active. The definition of "active" can change based on item type:

| Item                                               | Active State Condition                                                   |
| -------------------------------------------------- | ------------------------------------------------------------------------ |
| Talent                                             | Always active                                                            |
| Frame, Frame Trait, Passive CORE Power, CORE Bonus | Mech is marked as Active in Mech Sheet or Active Mode: Combat            |
| Active CORE Power                                  | CORE Power has been activated, bonus removed when CORE Power deactivates |
| Mod                                                | Mod is equipped to equipment that is not destroyed                       |
| Pilot Gear                                         | Always active                                                            |
| Reserve                                            | Always active until reserve is used or deleted                           |
| System                                             | Always active unless system is destroyed or in cascade                   |
| Weapon                                             | Always active unless weapon is destroyed                                 |
| Weapon Profile                                     | Active only when the profile is selected and the weapon is not destroyed |
| Deployable                                         | Deployable has been deployed                                             |

The optional type and size parameters will restrict any weapon-related bonus to those values. If no values are supplied, it will be treated as `all`. These filters are **exclusive** meaning that an item must satisfy all conditions to receive the bonus. For example, a Bonus that included an `Explosive` damage type and a `Launcher` weapon type would only apply to Launchers that dealt Explosive damage. To create eg. a system that increases the damage of all explosive weapons _and_ all ranged weapons, two Bonus objects should be used.

| ID                        | Detail                                       | Values    |
| ------------------------- | -------------------------------------------- | --------- |
| `skill_point`             | Add Pilot Skill Trigger point                | integer   |
| `mech_skill_point`        | Add Mech Skill (HASE) point                  | integer   |
| `talent_point`            | Add Pilot Talent point                       | integer   |
| `license_point`           | Add Pilot License point                      | integer   |
| `cb_point`                | Add Pilot CORE Bonus point                   | integer   |
| `range`                   | Add Range (including Threat) to weapons      | integer   |
| `damage`                  | Add Damage to weapons                        | integer   |
| `hp`                      | Add Mech HP                                  | integer   |
| `armor`                   | Add Mech Armor                               | integer   |
| `structure`               | Add Mech Structure                           | integer   |
| `stress`                  | Add Mech Reactor Stress                      | integer   |
| `heatcap`                 | Add Mech Heat Capacity                       | integer   |
| `repcap`                  | Add Mech Repair Capacity                     | integer   |
| `speed`                   | Add Mech Speed                               | integer   |
| `evasion`                 | Add Mech Evasion                             | integer   |
| `edef`                    | Add Mech E-Defense                           | integer   |
| `sensor`                  | Add Mech Sensor Range                        | integer   |
| `attack`                  | Add Mech Attack Bonus                        | integer   |
| `tech_attack`             | Add Mech Tech Attack                         | integer   |
| `grapple`                 | Add Mech Grapple Value                       | integer   |
| `ram`                     | Add Mech Ram Value                           | integer   |
| `save`                    | Add Mech Save                                | integer   |
| `sp`                      | Add Mech SP                                  | integer   |
| `size`                    | Add Mech Size                                | integer   |
| `ai_cap`                  | Add AI Capacity                              | integer   |
| `cheap_struct`            | Half cost for Structure repairs              | boolean   |
| `cheap_stress`            | Half cost for Reactor Stress repairs         | boolean   |
| `overcharge`              | Overcharge Track                             | DieRoll[] |
| `limited_bonus`           | Add Limited equipment uses                   | integer   |
| `pilot_hp`                | Add Pilot HP                                 | integer   |
| `pilot_armor`             | Add Pilot Armor                              | integer   |
| `pilot_evasion`           | Add Pilot Evasion                            | integer   |
| `pilot_edef`              | Add Pilot E-Defense                          | integer   |
| `pilot_speed`             | Add Pilot Speed                              | integer   |
| `deployable_hp`           | Add HP to all deployed Deployables           | integer   |
| `deployable_size`         | Add size to all deployed Deployables         | integer   |
| `deployable_charges`      | Add charges to all deployed Deployables      | integer   |
| `deployable_armor`        | Add armor to all deployed Deployables        | integer   |
| `deployable_evasion`      | Add evasion to all deployed Deployables      | integer   |
| `deployable_edef`         | Add edef to all deployed Deployables         | integer   |
| `deployable_heatcap`      | Add heatcap to all deployed Deployables      | integer   |
| `deployable_repcap`       | Add repcap to all deployed Deployables       | integer   |
| `deployable_sensor_range` | Add sensor range to all deployed Deployables | integer   |
| `deployable_tech_attack`  | Add tech attack to all deployed Deployables  | integer   |
| `deployable_save`         | Add save to all deployed Deployables         | integer   |
| `deployable_speed`        | Add speed to all deployed Deployables        | integer   |
| `drone_hp`                | Add HP to all deployed Drones                | integer   |
| `drone_size`              | Add size to all deployed Drones              | integer   |
| `drone_charges`           | Add charges to all deployed Drones           | integer   |
| `drone_armor`             | Add armor to all deployed Drones             | integer   |
| `drone_evasion`           | Add evasion to all deployed Drones           | integer   |
| `drone_edef`              | Add edef to all deployed Drones              | integer   |
| `drone_heatcap`           | Add heatcap to all deployed Drones           | integer   |
| `drone_repcap`            | Add repcap to all deployed Drones            | integer   |
| `drone_sensor_range`      | Add sensor range to all deployed Drones      | integer   |
| `drone_tech_attack`       | Add tech attack to all deployed Drones       | integer   |
| `drone_save`              | Add save to all deployed Drones              | integer   |
| `drone_speed`             | Add speed to all deployed Drones             | integer   |
| `pilot_gear_slots`        | Increase Pilot Gear capacity                 | integer   |
| `pilot_weapon_slots`      | Increase Pilot Weapon capacity               | integer   |

The `overwrite` flag will _overwrite_ any integer value bonus with the highest bonus of the same type from any source that has an `overwrite` flag. Which is to say: all applicable bonuses of that bonus ID will be collected and everything will be discarded _except for_ the bonus of the highest value _that has an `overwrite` flag_.
Eg: a mech with items that give +4, +2, +3 (overwrite) and +2 (overwrite) AI Cap will result in a +3 AI Cap bonus.
This flag is not necessary for non-integer values.

The `replace` flag will _replace_ **any integer value** in the target item, pilot, or mech with the total collected `replace` bonus value. Eg. a mech with a base HP of 8 and the following bonuses: +1, +1 and 3 (replace) will result in a mech with a final HP of **5** (5 replaced by 3, +1 +1). A mech with a base HP of 8 and the following bonuses: +1, 3 (replace), and 3 (replace) will result in a mech with a final HP of **7** (5 replaced by 3 + 3, then +1).

The `overwrite` and `replace` flags can be used together to create equipment that overrides the final computed bonus value with a flat value.

## Special Values

Any `integer` type bonus can be replaced with one of the following special value strings surrounded in brackets (eg. `"{ll}"`):

| ID     | Value               |
| ------ | ------------------- |
| `ll`   | Pilot License Level |
| `grit` | Pilot Grit          |

additionally, strings will be evaluated as an expression, then rounded up to the nearest integer, so `"2 + {ll}"` or `({grit}/2) + 1` are both valid expressions.
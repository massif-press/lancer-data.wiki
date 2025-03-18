# Enums

**NB:** Strings here are case-sensitive

### SystemType

| String          | Description                                                                                                                                 |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `AI`            | AI Systems (like OSIRIS-CLASS NHP)                                                                                                          |
| `Deployable`    | Systems that are or contain non-drone Deployable equipment, or Charges (like PATTERN-A SMOKE CHARGES or PATTERN-A JERICHO DEPLOYABLE COVER) |
| `Drone`         | Systems that are or contain one ore more Drone-type Deployables (like TURRET DRONES)                                                        |
| `Flight System` | Systems that add or allow flying movement (like EVA MODULE)                                                                                 |
| `Shield`        | Systems that add Overshield or another shielding mechanic (like ACESO STABILIZER)                                                           |
| `System`        | Non-typed/passive/generic activation Systems (like CUSTOM PAINT JOB or REINFORCED CABLING)                                                  |
| `Tech`          | Systems that include a Tech Activation or expand Invasion options (like BLACK ICE MODULE or NEUROSPIKE)                                     |

## MountType

| String       | Description      |
| ------------ | ---------------- |
| `Main`       | Main Mount       |
| `Heavy`      | Heavy Mount      |
| `Aux/Aux`    | Aux/Aux Mount    |
| `Aux`        | Aux Mount        |
| `Main/Aux`   | Main/Aux Mount   |
| `Flex`       | Flex Mount       |
| `Integrated` | Integrated Mount |

## ActivationType

| String       | Description                                    |
| ------------ | ---------------------------------------------- |
| `Free`       | Free Action                                    |
| `Protocol`   | Protocol                                       |
| `Quick`      | Quick Action                                   |
| `Full`       | Full Action                                    |
| `Invade`     | Invasion Option                                |
| `Full Tech`  | Full Tech Action                               |
| `Quick Tech` | Quick Tech Action                              |
| `Reaction`   | Reaction                                       |
| `Other`      | Other/Unsorted Action (Counted as Free Action) |

## WeaponType

| String     | Description |
| ---------- | ----------- |
| `Rifle`    | Rifle       |
| `Cannon`   | Cannon      |
| `Launcher` | Launcher    |
| `CQB`      | CQB         |
| `Nexus`    | Nexus       |
| `Melee`    | Melee       |

## WeaponSize

| String       | Description |
| ------------ | ----------- |
| `Aux`        | Auxiliary'  |
| `Main`       | Main'       |
| `Heavy`      | Heavy'      |
| `Superheavy` | Superheavy  |

## DieRoll

Overcharge takes a `DieRoll` array. This is currently not evaluated, but may be in the future. This array must include one or more strings of either an integer or a die roll:

```
XdY+N
```

Where X is number of dice, Y is number of die sides, and N (optional) is a flat bonus or new die roll. Examples:

```
1d6   2d20-2    3d6+1d20-1d8+2
```
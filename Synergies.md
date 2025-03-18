# Synergies

Synergies are used to convey hint text regarding talent rank or equipment interaction. They are available on `Talent Ranks`, `Frame Traits`, `Core Systems`, and `Equipment` as an array of `ISynergyData`

```ts
"synergies": ISynergyData[]
```

The `ISynergyData` object contains two mandatory and three optional fields. Location and detail - are mandatory and contain the display location for the synergy hint (see below) and the text (`detail`) of the synergy hint. `weapon_types` and `weapon_sizes` are optional filters for displaying synergies on weapons, and take `WeaponType` and `WeaponSize` enum values, respectively. Omitting these fields on weapons will cause them to be set to `any` -- useful if you are looking for a synergy hint on eg. a Melee weapon of any size, or a Superheavy weapon of any type.
Similarly `system_types` will filter system synergy hints to a specific type (eg. `Drone`) and will appear on all Systems if omitted (set to `any`).

```ts
{
  "locations": string[] // see below,
  "detail": string // v-html
  "weapon_types"?: WeaponType[]
  "system_types"?: SystemType[]
  "weapon_sizes"?: WeaponSize[]
}
```

## Synergy Locations

The following is a list of currently implemented synergy hint locations and their ID strings. To appear, a synergy must take at least one of these location IDs:

| ID                | Location                                                                                                  |
| ----------------- | --------------------------------------------------------------------------------------------------------- |
| active_effects    | The Active Effects panel near the top of the Active Mode view                                             |
| rest              | A panel near the top of the Active Mode:Rest view                                                         |
| weapon            | The body of the equipped weapon item panel in a loadout, as well as in the Skirmish/Barrage action modals |
| system            | The body of the equipped system item panel in a loadout, as well as in the Activation Action modals       |
| deployable        | Deployment action for deployable, deployable panel body                                                   |
| drone             | Deployment action for drone, drone panel body                                                             |
| move              | Next to the move pip bar, also within the Move menu/move Action tab                                       |
| boost             | Next to the Boost button, within the Boost Action modal                                                   |
| structure         | Next to the structure pip tracker in the Active Mode: Combat view                                         |
| armor             | Next to the armor pip tracker in the Active Mode: Combat view                                             |
| hp                | Next to the HP pip tracker in the Active Mode: Combat view                                                |
| overshield        | Next to the overshield pip tracker in the Active Mode: Combat view                                        |
| stress            | Next to the reactor stress pip tracker in the Active Mode: Combat view                                    |
| heat              | Next to the heat pip tracker in the Active Mode: Combat view                                              |
| repair            | Next to the repair capacity pip tracker in the Active Mode: Combat view                                   |
| core_power        | Next to the CORE power pip tracker in the Active Mode: Combat view                                        |
| overcharge        | Next to the overcharge pip tracker in the Active Mode: Combat view                                        |
| ram               | Ram Action modal                                                                                          |
| grapple           | Grapple Action modal                                                                                      |
| tech_attack       | Tech Attack Action modal                                                                                  |
| overcharge        | Overcharge Action modal                                                                                   |
| skill_check       | Skill Check Action modal                                                                                  |
| overwatch         | Overwatch Action modal                                                                                    |
| improvised_attack | Improvised Attack Action modal                                                                            |
| disengage         | Disengage Action modal                                                                                    |
| dismount          | Dismount Action modal                                                                                     |
| stabilize         | Stabilize Action modal                                                                                    |
| tech              | Quick and Full Tech Attack modals                                                                         |
| lock_on           | Lock On Action modal                                                                                      |
| hull              | mouseover tooltip for HULL stat                                                                           |
| agility           | mouseover tooltip for AGILITY stat                                                                        |
| systems           | mouseover tooltip for SYSTEMS stat                                                                        |
| engineering       | mouseover tooltip for ENGINEERING stat                                                                    |
| pilot_weapon      | Pilot Weapon panel and action modal                                                                       |
| cascade           | Cascade warning panel                                                                                     |

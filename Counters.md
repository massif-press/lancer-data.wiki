
# Counters (ICounterData)

Counters are tick/clock/track managers available on the Pilot Active mode under the COUNTERS heading. Pilots can create, edit, and delete custom counters, but adding one to an item will generate an automatic, permanent counter that will always be available if the prerequisites are met (item is equipped, talent is unlocked, etc.)

Counter value **will** persist in Pilot Save Data, so giving these counters a unique ID is necessary.

```ts
{
  "id": string,
  "name": string,
  "default_value"?: number,
  "min"?: number,
  "max"?: number
}
```

All numbers must be integers. If you do not provide a `default_value`, the counter will start at `0`. If you do not provide a `min` or a `max` they will be set to `-MAX_INT` and `MAX_INT`, respectively

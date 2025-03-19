Adds additional user-selectable PC Backgrounds. These must be stored under a file named `backgrounds.json` that contains a single array of background data objects:

```ts
{
  "id": string,
  "name": string,
  "description": string, // v-html
  "skills"?: string[] // Use ids from skills.json
}
```
The `skills` field is an optional array of skill IDs from `skills.json`, used to present example skill triggers for a background. 

When creating a character, a user may choose to have C/C auto-populate the pilot with 1 point in each of the example skill triggers.
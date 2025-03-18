# Backgrounds (backgrounds.json)

```ts
{
  "id": string,
  "name": string,
  "description": string, // v-html
  "skills"?: string[] // Use ids from skills.json
}
```
The `skills` field is an optional array of skill IDs from `skills.json`, used to present example skill triggers for a background. Upon selection of a background, if a pilot currently has no skill trigger points assigned, C/C will attempt to auto-populate the pilot with 1 point in each of the example skill triggers.
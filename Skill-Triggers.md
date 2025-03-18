# Skill Triggers (skills.json)

```ts
{
  "id": string,
  "name": string,
  "description": string, // terse, prefer fewest characters
  "detail": string, // v-html
  "family": "str" | "con" | "dex" | "int" | "cha"
}
```

## Skill Family

The "skill family" ("str", "con", "dex", "int", "cha") only determines _where_ on the Skill Trigger list the item appears, and has no mechanical effect. This is useful for arranging new skills with similar ones.
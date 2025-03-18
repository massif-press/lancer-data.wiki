# Tags (tags.json)

```ts
{
  "id": string,
  "name": string,
  "description": string, // v-html, see note below
  "hidden"?: boolean
  "filter_ignore"?: boolean
}
```

`hidden` is used to render app UI features and cannot be added to - however - these hidden tags can be given to custom content:
Tag ID|Behavior
---|---
`tg_set_max_uses`| Set item maximum uses
`tg_set_damage_type`| Set item damage type
`tg_set_damage_value`| Set item damage value

`filter_ignore` will prevent this tag from appearing in equipment filters. Mostly this is used to avoid redundancies in the filter menu (eg, tagged range types), but may be useful in other circumstances.

## {VAL}

Tag descriptions may include the string "`{VAL}`", a token that will be replaced with any `val` parameter passed to the ITagData object of tagged equipment. For example, the following tag:

```ts
{
  "id": "tg_my_tag",
  "name": "My Tag",
  "description": "The value is: {VAL}"
}
```

provided with the following ITagData:

```ts
{
  "id": "tg_my_tag",
  "val" "Hello World!"
}
```

will render in COMP/CON as:

```
The value is: Hello World!
```

It's important to keep in mind that all `val` passed to the description will be rendered as a string, so eg. `2 + 2` will render as "2 + 2" and not "`4`"

## ITagData

```ts
{
  "id": string,
  "val" string | number
}
```

Tags related to item type and activation costs will be automatically applied by COMP/CON (such as eg. `tg_quick_action` or `tg_drone`)
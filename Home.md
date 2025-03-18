JSON data spec for Massif Press' Lancer TTRPG

The `lancer-data` npm package is available at `@massif/lancer-data`.

# Overview

This guide serves as documentation for authors of custom LANCER content who want to provide their players with associated COMP/CON content packages.

If you are interested in submitting your content package to be included in the directory within COMP/CON, please check the [LANCER Community Content Packs](#LANCER-Community-Content-Packs) section

A working example of custom data can be found [here](https://github.com/massif-press/long-rim-data), in the Long Rim player data repository. Additionally, all item data for the Core book can be found within this repository.

If you have any additional questions after reading this document, please contact me at @Beeftime#0558 in the `#comp-con-homebrew` channel on [the official LANCER Discord](https://discord.gg/Qu3C4te)

## Adding Content to COMP/CON

COMP/CON comes with the Core book data already loaded, but other data (official and otherwise) must be loaded via a Lancer Content Package (.lcp) file, a renamed .zip archive.

### LCP Structure

Your content package is contained in a single-level folder that, at minimum, contains an [lcp_manifest.json](#lcp_manifestjson) file that looks, at minimum, like this:

```json
{
  "name": "My content package name",
  "author": "My name or organization",
  "description": "A short description of my LCP <i>HTML-enabled</i>",
  "version": "1.0"
}
```

A working, but content-less, folder structure would look like this:

```
my homebrew folder
│   lcp_manifest.json
```

additional data will be included in the folder on the same level as the `info.json` file. _Content folders should not have any depth_.

Optionally, you can include the following fields in your manifest:

```json
  "item_prefix": "example_prefix_",
  "image_url": "URL to a thumbnail image",
  "website": "Website URL to my LCP's source"
  "dependencies": LcpDependency[] // see below
```

#### LCP Dependencies

LCPs can declare dependencies: other LCPs required for it to function. These dependencies are declared in the `dependencies` field of the LCP manifest, and are an array of `LcpDependency` objects:

```ts
{
  "name": string, // name of the dependency
  "version": string, // version of the dependency
  "link"?: string // link to the dependency's website
}
```

The `name` field must **exactly match** the `name` field of the dependency's manifest.

The `version` field must be a [semver](https://semver.org/) version string, and must match the dependency's version. COMP/CON defaults to "this version or later", for example, if the user has already installed dependency version `2.0.0` and the dependency required is `1.0.1`, COMP/CON will accept it. COMP/CON will not accept a dependency of `0.5.0` or `1.0.0`. However, there are two special characters that can modify this behavior:

- `*` will accept any version of the dependency, as long as the name matches.
- `=X.X.X` will only accept the exact version of the dependency (X.X.X), and will not accept any other version. For example, if the version string is `=1.0.0`, COMP/CON will only accept version `1.0.0` of the dependency, not `1.0.1`, or `2.0.0`.

The `link` field is optional, and if provided will be displayed in the Content Pack Manager to help users find and download the required content packs. While this is not a required field, it's strongly recommended to include it.

COMP/CON will automatically sort and load LCPs in order based on required dependencies, and will not load an LCP if it has an unsatisfied dependency. The user will be notified of any missing dependencies in the Content Pack Manager.

### Troubleshooting

Most of the time, issues related to LCPs come from malformed LCP data.

Further questions can be answered in the #comp-con-homebrew channel in the LANCER Discord.

# LANCER Community Content Packs

If you'd like to submit your content pack for inclusion within COMP/CON, there are a few requirements:

- Compatible with the new item regime, as described by this document.
- Downloadable through an itch.io page (free or paid)
- Nominated by the community as a good asset, even for people that aren't on the Discord or otherwise tied in to the greater Lancer community (ie: has been playtested, doesn't require other assets, only references already-published material, etc)
- Does not contain any questionable or illegal content, nor any content not owned by the author.
- Passes a final content and code pass

If these standards are acceptable, please contact me at @Beeftime#0558 in [the official LANCER Discord](https://discord.gg/Qu3C4te), ideally within the #comp-con-homebrew channel.

## Extending COMP/CON Code

COMP/CON is an open-source project and may be forked freely. However, if you want to submit code for novel features to support your content packs (or otherwise), that's totally acceptable. Please notify me at @Beeftime#0558 in [the official LANCER Discord](https://discord.gg/Qu3C4te), in the #comp-con channel and we can discuss the details.

Additionally, I am available for commissioned work to develop COMP/CON features at your direction (outside of currently-planned features, etc.). Please contact me on the Discord for rates, timeframe, and further information.

# Structure

COMP/CON's LANCER data is stored as JSON data that is then parsed on app load to hydrate an item database. Lancer Content Packs (LCPs) with additional content can be parsed by C/C provided they follow the schema detailed below. These content packs will be **appended** to the core content in this repo (meaning it is impossible to overwrite a piece of core equipment, even if they share an ID).

Content packs must follow the same folder and naming conventions as the `lib` folder in this repo: for example, to add a custom background in my LCP, I must include a `backgrounds.json` that contains a single array with objects containing `id`, `name`, and `description` fields, as described here. LCPs are .zip files with a renamed extension (though C/C will be able to parse .zips), and an update to the LCP authoring tools is underway. LCPs must contain, at minimum, a `lcp_manifest.json` with the fields described below.

If this document is insufficient, please use the core data files in the `lib` folder as reference. If you have a further question or suggestion, please contact me in #comp-con or #comp-con-homebrew in the LANCER Discord.

## JSON

Editing or creating COMP/CON homebrew requires a working knowledge of JavaScript Object Notation, or JSON. Information about JSON structure and writing JSON is outside the scope of this document, but the Mozilla MDN web docs contain excellent resources on the subject: https://www.json.org/json-en.html

### Schema Notation

In this document, data object properties are notated with name and type. Many COMP/CON data objects allow, but do not require, certain properties, and may be safely omitted. These are marked below with a `?`

Example notation:

```ts
{
  "required_property": string,
  "required_sub_object": IObject,
  "optional_enum"?: EnumeratedType
  "optional_property"?: number
}
```

Omitting one or both of the optional properties would allow C/C to correctly parse this object. Omitting any of the required properties would cause C/C to fail to load the LCP correctly.

## Item IDs

COMP/CON, whenever it can, references item data by ID. This means two very important things:

1. IDs must be unique for data to be referenced correctly. If there are two items with the same ID there's no guarantee as to which one will be referenced, so it's in your best interests to have longer, specific IDs. Consider the following format: `my-lcp-prefix_data-type-prefix_my_item_name`. Long IDs will not perceptibly slow down item references.

2. If you change and item ID, user data that references that item will break (in one form or another). To the extent possible, ensure that item IDs stay the same through future versions of your LCP

## Enums

Where possible, C/C tends to use enums for sets of distinct values that won't change (short of some future LANCER expansion), and type strings where more variability is required. A list of the valid enum string values can be found at the end of this document. These can be recognized in code snippets as any nonstandard typing that's not an Interface (ie not named like `IFooData`)

## Interfaces

Interfaces are denoted with an `I`- (and usually -`Data`), such as in `IActionData`, and are described in this document in the first instance they appear (or ar linked to the relevant documentation). Definitions can be found by following the link or searching for the interface name.


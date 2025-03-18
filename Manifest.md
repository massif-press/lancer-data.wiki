# Manifest (lcp_manifest.json)

Contains LCP metadata. This file is **required** for all LCPs.

```ts
{
  "name": string,
  "author": string,
  "description": string, // html enabled
  "version": string, // semver string, see below
  "image_url"?: "URL to a thumbnail image",
  "website"?: "Website URL to my LCP's source"
  "dependencies"?: LcpDependency[] // see below
}
```

The `version` must be parseable under the [Semantic Versioning](https://semver.org/) guidelines, where versions take the form `X.Y.Z`. Typically this corresponds to `Major Version . Minor Version . Patch`, but in terms of interfacing with COMP/CON correctly these must all be numbers that *increment* in sequence. Breaking semver guidelines may result in failure to correctly manage LCP dependencies.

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

The `link` field is optional, and if provided will be displayed in the Content Pack Manager to help users find and download the required content packs. While this is not a required field, it is strongly recommended.

COMP/CON will automatically sort and load LCPs in order based on required dependencies, and will not load an LCP if it has an unsatisfied dependency. The user will be notified of any missing dependencies in the Content Pack Manager.
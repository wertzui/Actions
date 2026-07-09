# Actions

Reusable GitHub Actions and Workflows for .NET and npm projects — covering version checking, NuGet/npm publishing, and full CI pipelines.

---

## Contents

| Name | Type | Description |
| ---- | ---- | ----------- |
| [`nuget-build`](#nuget-build-workflow) | Reusable Workflow | Build, test, pack, and publish .NET NuGet packages end-to-end |
| [`npm-build`](#npm-build-workflow) | Reusable Workflow | Build, test, pack, and publish npm packages (e.g. Angular libraries) end-to-end |
| [`install-dotnet-version`](#install-dotnet-version) | Composite Action | Install the `dotnet-version` CLI tool from NuGet or a local build |
| [`check-dotnet-version`](#check-dotnet-version) | Composite Action | Verify all packaged projects have version bumps since a base ref |
| [`read-dotnet-version`](#read-dotnet-version) | Composite Action | Read version metadata and generate git tags and release notes |
| [`publish-dotnet-packages`](#publish-dotnet-packages) | Composite Action | Collect `.nupkg` files, log in via OIDC, and push to NuGet.org |
| [`install-node-version`](#install-node-version) | Composite Action | Install the `node-version` CLI (`node-version-reader`) from npm |
| [`check-npm-version`](#check-npm-version) | Composite Action | Verify every changed publishable package has been version-bumped since a base ref (`node-version check`) |
| [`read-npm-version`](#read-npm-version) | Composite Action | Read npm version metadata for all publishable packages and generate git tags and release notes |
| [`publish-npm-package`](#publish-npm-package) | Composite Action | Pack and publish every built (non-private) package under the dist directory to a registry |

---

## Reusable Workflow

### `nuget-build` Workflow

A complete end-to-end CI/CD pipeline: restore → build → test → version-check → pack → publish → GitHub release.

#### Usage

```yaml
jobs:
  release:
    uses: wertzui/Actions/.github/workflows/nuget-build.yml@main
    with:
      solution_file: MySolution.slnx   # required — path to your .sln or .slnx
      # dotnet_version: '10.0.x'       # optional — default: '10.0.x'
      # filter: 'GeneratePackageOnBuild=true'  # optional — selects which projects to publish
      # base: 'main'                   # optional — base ref for version-bump check
    secrets:
      nuget_user: ${{ secrets.NUGET_USER }}
```

#### Required permissions on the calling job

```yaml
permissions:
  contents: write   # push git tags and create GitHub releases
  id-token: write   # NuGet OIDC login
```

#### Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `solution_file` | ✅ | — | Path to the `.sln` or `.slnx` solution file |
| `dotnet_version` | ❌ | `10.0.x` | .NET SDK version to set up |
| `filter` | ❌ | `GeneratePackageOnBuild=true` | `dotnet-version` filter to select packaged projects |
| `tool_version` | ❌ | *(latest)* | Version of `DotnetVersionReader` to install; leave empty for latest |
| `base` | ❌ | `main` | Git ref to compare versions against for the version-bump check |
| `release_tag` | ❌ | `release-<short-sha>` | Combined GitHub release tag. Defaults to a commit-based value shared with `npm-build` so both converge on one release |
| `release_name` | ❌ | `Release <short-sha>` | Combined GitHub release name; defaults to a commit-based value shared with `npm-build` |

> **Shared release:** the release tag/name default to a commit-based value
> (`release-<short-sha>`) that is identical to `npm-build`'s. When both workflows
> run for the same commit they publish to **one** shared GitHub release, each
> appending its own packages (the release notes and assets are merged, not
> overwritten).

#### Secrets

| Secret | Required | Description |
| ------ | -------- | ----------- |
| `nuget_user` | ✅ | NuGet username for OIDC login |

---

### `npm-build` Workflow

A complete end-to-end CI/CD pipeline for npm packages (such as Angular libraries built with `ng build` / `ng-packagr`): install → build → test → version-check → pack → publish → GitHub release.

You pass only the workspace `package.json`. All publishable packages are
discovered automatically with the `node-version` CLI, which scans the workspace
directory for non-private `package.json` files (`node_modules`, `.git`, `dist`,
`build`, `out`, and `coverage` are skipped). Each is version-checked, then the
built output under `dist` is packed and published — analogous to how
`nuget-build` processes every `.csproj` in a solution.

When `test_command` is set, the workflow installs a headless Chrome
(via `browser-actions/setup-chrome`), exposes it through the `CHROME_BIN`
environment variable, and runs the Vitest-based `@angular/build:unit-test`
runner with `--browsers=chromeheadless --watch=false` by default
(override with `test_args`).

Because GitHub masks raw secret values to `''` when they cross job /
reusable-workflow boundaries, the calling workflow encrypts the npm automation
token with the `encrypt-value` action and passes the ciphertext in. This
workflow decrypts it just before publishing.

#### Usage

```yaml
jobs:
  encrypt:
    runs-on: ubuntu-latest
    outputs:
      encrypted_npm_token: ${{ steps.encrypt.outputs.encrypted }}
    steps:
      - id: encrypt
        uses: wertzui/Actions/.github/actions/encrypt-value@main
        with:
          value: ${{ secrets.NPM_TOKEN }}
          key: ${{ secrets.ENCRYPTION_KEY }}

  release:
    needs: encrypt
    permissions:
      contents: write   # push git tags and create GitHub releases
      id-token: write   # only needed when provenance is enabled
    uses: wertzui/Actions/.github/workflows/npm-build.yaml@main
    with:
      workspace_package_json: src/HAL/HAL.Client.Angular/package.json
      encrypted_npm_token: ${{ needs.encrypt.outputs.encrypted_npm_token }}
    secrets:
      encryption_key: ${{ secrets.ENCRYPTION_KEY }}
```

#### Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `workspace_package_json` | ✅ | — | Path to the workspace `package.json`. Publishable packages are discovered by scanning its directory with `node-version` |
| `dist_subdir` | ❌ | `dist` | Subdirectory (relative to the workspace) holding the built output; every non-private `package.json` underneath is published |
| `package_filter` | ❌ | `private=^(?!true)` | `node-version --filter` expression selecting which packages to version-check and read |
| `node_version` | ❌ | `22.x` | Node.js version to set up |
| `build_command` | ❌ | `build` | npm script (run via `npm run`) used to build the library |
| `build_args` | ❌ | *(none)* | Extra arguments passed to the build command after `--`, e.g. `--configuration production` |
| `test_command` | ❌ | *(none)* | npm script used to run tests; leave empty to skip testing |
| `test_args` | ❌ | `--browsers=chromeheadless --watch=false` | Extra arguments passed to the test command after `--`. Defaults to a single Vitest run in headless Chrome |
| `tool_version` | ❌ | *(latest)* | Version of `node-version-reader` to install (provides the `node-version` CLI); leave empty for latest |
| `base` | ❌ | `main` | Git ref to compare versions against for the version-bump check |
| `registry` | ❌ | `https://registry.npmjs.org` | npm registry URL to publish to |
| `access` | ❌ | `public` | npm access level for the published package (`public` or `restricted`) |
| `provenance` | ❌ | `false` | When `true`, publishes with npm provenance (requires `id-token: write`) |
| `release_tag` | ❌ | `release-<short-sha>` | Combined GitHub release tag. Defaults to a commit-based value shared with `nuget-build` so both converge on one release |
| `release_name` | ❌ | `Release <short-sha>` | Combined GitHub release name; defaults to a commit-based value shared with `nuget-build` |
| `encrypted_npm_token` | ❌ | *(none)* | AES-256-GCM encrypted npm auth token produced by the `encrypt-value` action |

> **Shared release:** the release tag/name default to a commit-based value
> (`release-<short-sha>`) that is identical to `nuget-build`'s. When both
> workflows run for the same commit they publish to **one** shared GitHub
> release, each appending its own packages (the release notes and assets are
> merged, not overwritten).

#### Secrets

| Secret | Required | Description |
| ------ | -------- | ----------- |
| `encryption_key` | ❌ | Passphrase used to decrypt `encrypted_npm_token` (must match the one used to encrypt) |

---

## Composite Actions

### `install-dotnet-version`

Makes the [`dotnet-version`](https://github.com/wertzui/DotnetVersionReader) CLI tool available on `PATH` by installing it from NuGet.org or by locating a locally-built binary.

#### Usage

```yaml
- uses: wertzui/Actions/.github/actions/install-dotnet-version@main
  with:
    version: ''             # optional — leave empty for latest stable
    use_local_build: false  # optional — use a binary already built in the workspace
```

#### Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `version` | ❌ | *(latest)* | Version to install from NuGet.org. Ignored when `use_local_build` is `true` |
| `use_local_build` | ❌ | `false` | Skip NuGet install; find the built executable in the workspace and add it to `PATH` |

---

### `check-dotnet-version`

Compares the version numbers of all packaged projects against a base git ref. Fails the step and writes a job summary if any project has not been bumped.

#### Usage

```yaml
- uses: wertzui/Actions/.github/actions/check-dotnet-version@main
  with:
    input: MySolution.slnx          # required
    base: main                      # required — tag, branch, or SHA to compare against
    filter: 'GeneratePackageOnBuild=true'  # optional
    output: table                   # optional — table | json | csv
```

#### Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `input` | ✅ | — | Path to the `.slnx` or `.csproj` file |
| `base` | ✅ | — | Git ref to compare versions against |
| `filter` | ❌ | *(none)* | Property filter expression (e.g. `GeneratePackageOnBuild=true`) |
| `output` | ❌ | `table` | Output format: `table`, `json`, or `csv` |

---

### `read-dotnet-version`

Reads version metadata from a solution or project file. Optionally git-tags the current commit and produces structured outputs ready for use in a GitHub release step.

#### Usage

```yaml
- uses: wertzui/Actions/.github/actions/read-dotnet-version@main
  id: read-versions
  with:
    input: MySolution.slnx
    filter: 'GeneratePackageOnBuild=true'
    create_tags: 'true'
```

#### Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `input` | ✅ | — | Path to the `.slnx` or `.csproj` file |
| `filter` | ❌ | *(none)* | Property filter expression |
| `create_tags` | ❌ | `false` | When `true`, git-tags the current commit for each package and creates a combined release tag |
| `release_tag` | ❌ | *(version-derived)* | Override for the combined release tag. Set to a commit-based value so multiple workflows building the same commit share one release |
| `release_name` | ❌ | *(version-derived)* | Override for the combined release name |

#### Outputs

| Output | Description |
| ------ | ----------- |
| `json` | JSON array of `{ Name, Version }` objects for all matched projects |
| `tags` | Newline-separated list of individual package tags (`Name-vVersion`) |
| `release_tag` | Combined release tag (the `release_tag` input when set, else `release-MyPkg-v1.2.3`) |
| `release_name` | Human-readable release name (the `release_name` input when set, else `Release: MyPkg 1.2.3`) |
| `release_body` | Markdown-formatted release body listing all packages and their versions |

---

### `publish-dotnet-packages`

Collects `.nupkg` and `.snupkg` files from the workspace, authenticates to NuGet.org via OIDC, and pushes all packages. Outputs the file list for use in a subsequent GitHub release step.

#### Usage

```yaml
- uses: wertzui/Actions/.github/actions/publish-dotnet-packages@main
  id: publish
  with:
    nuget_user: ${{ secrets.NUGET_USER }}
```

#### Inputs

| Input | Required | Description |
| ----- | -------- | ----------- |
| `nuget_user` | ✅ | NuGet username for OIDC login (typically a repository secret) |

#### Outputs

| Output | Description |
| ------ | ----------- |
| `package_files` | Newline-separated list of all `.nupkg` and `.snupkg` file paths that were published |

---

### `install-node-version`

Installs the [`node-version`](https://www.npmjs.com/package/node-version-reader)
CLI (from the `node-version-reader` npm package) globally so it is available on
`PATH`. `read-npm-version` uses this CLI to read package versions.

#### Usage

```yaml
- uses: wertzui/Actions/.github/actions/install-node-version@main
  with:
    version: ''   # optional — leave empty for the latest release
```

#### Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `version` | ❌ | *(latest)* | Version of `node-version-reader` to install from the npm registry |

---

`check-npm-version` and `read-npm-version` discover packages with the
[`node-version`](#install-node-version) CLI: it scans `workspace_dir` for
`package.json` files matching a `--filter` (non-private by default), skipping
`node_modules`, `.git`, `dist`, `build`, `out`, and `coverage`. Both require
`node-version` on `PATH` — run [`install-node-version`](#install-node-version)
first. `publish-npm-package` works on the **built** output instead: it packs and
publishes every non-private `package.json` found under `dist_dir`.

### `check-npm-version`

Runs `node-version check` to verify that every publishable package whose files
changed since a base git ref has had its version bumped. Fails the step and
writes a job summary if any bump is required. Brand-new packages (absent at the
base ref) and packages with no relevant changes pass automatically.

#### Usage

```yaml
- uses: wertzui/Actions/.github/actions/check-npm-version@main
  with:
    workspace_dir: src/HAL/HAL.Client.Angular   # required — scanned for package.json files
    base: main                                   # required — tag, branch, or SHA
    # filter: 'private=^(?!true)'                # optional — which packages to check
```

#### Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `workspace_dir` | ✅ | — | Directory scanned for `package.json` files |
| `base` | ✅ | — | Git ref to compare the versions against |
| `filter` | ❌ | `private=^(?!true)` | `node-version --filter` expression selecting which packages to check |

---

### `read-npm-version`

Discovers all publishable packages under `workspace_dir` with the
[`node-version`](#install-node-version) CLI, reads their `name`/`version`, and
produces aggregated release metadata. Optionally git-tags the current commit with
each package tag and a combined release tag. Requires `node-version` on `PATH` —
run [`install-node-version`](#install-node-version) first.

#### Usage

```yaml
- uses: wertzui/Actions/.github/actions/read-npm-version@main
  id: read-versions
  with:
    workspace_dir: src/HAL/HAL.Client.Angular
    # filter: 'private=^(?!true)'   # optional — which packages to read
    create_tags: 'true'
```

#### Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `workspace_dir` | ✅ | — | Directory scanned for `package.json` files |
| `filter` | ❌ | `private=^(?!true)` | `node-version --filter` expression selecting which packages to read |
| `create_tags` | ❌ | `false` | When `true`, git-tags the current commit for each package and creates a combined release tag |
| `release_tag` | ❌ | *(version-derived)* | Override for the combined release tag. Set to a commit-based value so multiple workflows building the same commit share one release |
| `release_name` | ❌ | *(version-derived)* | Override for the combined release name |

#### Outputs

| Output | Description |
| ------ | ----------- |
| `json` | JSON array of `{ Name, Version }` objects for all matched packages |
| `tags` | Newline-separated list of package tags (`Name-vVersion`) |
| `release_tag` | Combined release tag (the `release_tag` input when set, else `release-my-package-v1.2.3`) |
| `release_name` | Human-readable release name (the `release_name` input when set, else `Release: @scope/my-package 1.2.3`) |
| `release_body` | Markdown-formatted release body listing all packages and their versions |

---

### `publish-npm-package`

Packs and publishes every non-private `package.json` found under `dist_dir`
(the built output) using the supplied auth token. When the token is empty, the
packages are only packed (useful for dry runs). Outputs the packed `.tgz` tarball
paths for use in a subsequent GitHub release step.

#### Usage

```yaml
- uses: wertzui/Actions/.github/actions/publish-npm-package@main
  id: publish
  with:
    dist_dir: src/HAL/HAL.Client.Angular/dist
    npm_token: ${{ steps.decrypt.outputs.decrypted }}
    access: public
```

#### Inputs

| Input | Required | Default | Description |
| ----- | -------- | ------- | ----------- |
| `dist_dir` | ✅ | — | Build output directory; every non-private `package.json` underneath is packed and published |
| `npm_token` | ❌ | *(none)* | npm auth token; when empty, the packages are only packed, not published |
| `registry` | ❌ | `https://registry.npmjs.org` | npm registry URL to publish to |
| `access` | ❌ | `public` | npm access level (`public` or `restricted`) |
| `provenance` | ❌ | `false` | When `true`, publishes with npm provenance |

#### Outputs

| Output | Description |
| ------ | ----------- |
| `package_files` | Newline-separated list of the packed `.tgz` tarball path(s) |

---

## License

[MIT](LICENSE)

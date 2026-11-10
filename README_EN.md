# GitHub Actions

> Reusable workflows and composite actions used by OSS repositories.
> Covers versioning, releases (NuGet / UPM / Godot), Unity / .NET CI, and benchmark dispatching.
>
> Call a reusable workflow from your repository with `uses: TeamMoirai/GitHubActions/.github/workflows/<workflow>.yaml@master`,
> and a composite action with `uses: TeamMoirai/GitHubActions/.github/actions/<action>@master`.

[![actions lint](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_actions-lint.yaml/badge.svg)](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_actions-lint.yaml)
[![Readme_CN](https://img.shields.io/badge/README-中文-red)](https://github.com/TeamMoirai/GitHubActions/blob/master/README.md)

[![Test benchmark-runnable](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-benchmark-runnable.yaml/badge.svg?event=pull_request)](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-benchmark-runnable.yaml)
[![Test check-metas](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-check-metas.yaml/badge.svg?event=pull_request)](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-check-metas.yaml)
[![Test checkout](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-checkout.yaml/badge.svg?event=pull_request)](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-checkout.yaml)
[![Test clean-packagejson-branch](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-clean-packagejson-branch.yaml/badge.svg?event=pull_request)](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-clean-packagejson-branch.yaml)
[![Test create-release](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-create-release.yaml/badge.svg?event=pull_request)](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-create-release.yaml)
[![Test setup-dotnet](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-setup-dotnet.yaml/badge.svg?event=pull_request)](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-setup-dotnet.yaml)
[![Test update-packagejson](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-update-packagejson.yaml/badge.svg?event=pull_request)](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_test-update-packagejson.yaml)

<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
# 📖 Table of Contents

- [🔑 Required Secrets](#-required-secrets)
- [♻️ Reusable Workflows](#-reusable-workflows)
  - [clean-packagejson-branch](#clean-packagejson-branch)
  - [create-release](#create-release)
  - [dd-event-post](#dd-event-post)
  - [increment-version](#increment-version)
  - [prevent-github-change](#prevent-github-change)
  - [stale-issue](#stale-issue)
  - [update-packagejson](#update-packagejson)
  - [benchmark-loader](#benchmark-loader)
  - [benchmark-execute](#benchmark-execute)
  - [benchmark-cleanup](#benchmark-cleanup)
  - [actions-timeline](#actions-timeline)
- [🛠️ TeamMoiraiActions CLI](#-teammoiraiactions-cli)
  - [validate-tag](#validate-tag)
- [🎬 Composite Actions](#-composite-actions)
  - [benchmark-progress-comment](#benchmark-progress-comment)
  - [benchmark-runnable](#benchmark-runnable)
  - [check-metas](#check-metas)
  - [checkout](#checkout)
  - [download-artifact](#download-artifact)
  - [setup-dotnet](#setup-dotnet)
  - [unity-builder](#unity-builder)
  - [upload-artifact](#upload-artifact)
- [🤝 Special Thanks](#-special-thanks)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# 🔑 Required Secrets

Some workflows require GitHub Secrets to be configured in the repository settings. Go to **Settings → Secrets and variables → Actions** to add them.

| Secret Name | Used By | Description |
| ---- | ---- | ---- |
| `NUGET_KEY` | `create-release` | NuGet.org API key for pushing packages (only used when `nuget-push: true`) |
| `DD_API_KEY` | `dd-event-post` | Datadog API key for posting events |
| `ACTIONBOT_APPID` | `update-packagejson` | GitHub App ID for bot token authentication |
| `ACTIONBOT_PRIVATE_KEY` | `update-packagejson` | GitHub App private key for bot token authentication |
| `AZURE_OIDC_CLIENTID` | `benchmark-cleanup`, `benchmark-execute` | Azure AD application client ID (OIDC login) |
| `AZURE_OIDC_TENANTID` | `benchmark-cleanup`, `benchmark-execute` | Azure AD tenant ID (OIDC login) |
| `AZURE_OIDC_SUBSCRIPTIONID` | `benchmark-cleanup`, `benchmark-execute` | Azure subscription ID (OIDC login) |
| `BENCHMARK_VM_SSH_KEY` | `benchmark-execute` | SSH private key for connecting to benchmark VMs |

> [!NOTE]
> Secrets are only required when the corresponding workflow feature is used. For example, `NUGET_KEY` is only needed when `nuget-push: true` is passed to `create-release`.

> [!TIP]
> When calling reusable workflows, use `secrets: inherit` to pass repository secrets to the called workflow.

# ♻️ Reusable Workflows

All workflows below are triggered by `workflow_call` and can be referenced from any repository:

```yaml
jobs:
  <job-name>:
    uses: TeamMoirai/GitHubActions/.github/workflows/<workflow>.yaml@master
    with:
      # inputs
    secrets: inherit
```

## clean-packagejson-branch

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/clean-packagejson-branch.yaml)

Delete a specified GitHub branch. Mainly used for cleaning up branches created by the [update-packagejson](#update-packagejson) workflow. To prevent accidental deletion, the following limitations apply:

1. The branch is NOT the default branch.
2. The branch is created & committed by github-actions[bot].

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `branch` | string | ✅ | Branch name to delete |

| Output | Description |
| ---- | ---- |
| `branch-deleted` | Whether the branch was deleted (`true` / `false`) |

**Sample usage**

```yaml
name: Build-Release

on:
  workflow_dispatch:

jobs:
  cleanup:
    permissions:
      contents: write
    uses: TeamMoirai/GitHubActions/.github/workflows/clean-packagejson-branch.yaml@master
    with:
      branch: branch_name_to_delete
```

## create-release

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/create-release.yaml)

Create a GitHub Release, optionally push NuGet packages and upload release assets. Mainly used for NuGet and Unity release workflows.

Required secrets.

| SecretKey | When | Description |
| ---- | ---- | ---- |
| `NUGET_KEY` | `with.nuget-push` is true | This secret is required to push nupkg, snupkg to NuGet.org |

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `tag` | string | ✅ | Git tag to create (sample `1.0.0`) |
| `commit-id` | string | ✅ | Commit ID to checkout when creating the release & tag. Empty string uses the current ref |
| `dry-run` | boolean | ✅ | If true, nothing is uploaded and the release is deleted with its tag 60 seconds after creation |
| `require-validation` | boolean | Optional (default: true) | If true, tag validation failure fails the workflow |
| `release-format` | string | Optional (default: `v{0}`) | Release title format, e.g. `Ver.{0}` → `Ver.1.0.0`, `{0}` → no prefix |
| `release-upload` | boolean | Optional (default: false) | If true, upload `release-asset-path` to the release assets |
| `release-asset-path` | string | Optional | List of asset paths to upload (newline separated) |
| `download-run-id` | string | Optional | Download artifacts from the specified workflow run (default: current run) |
| `nuget-push` | boolean | Optional (default: false) | If true, push nupkg, snupkg using `NUGET_KEY` |
| `nuget-path` | string | Optional | Glob list of NuGet package paths (newline separated) |

> [!WARNING]
> `nuget-push` and `nuget-path` are marked as **DEPRECATED** in the workflow. Prefer writing your own NuGet Trusted Publishing push step in your workflow instead. The existing API key based push still works.

**Sample usage**

Create release only.

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: git tag you want create. (sample 1.0.0)"
        required: true
      dry-run:
        description: "dry_run: true will never create release/nuget."
        required: true
        default: false
        type: boolean

jobs:
  create-release:
    uses: TeamMoirai/GitHubActions/.github/workflows/create-release.yaml@master
    with:
      commit-id: ''
      tag: ${{ inputs.tag }}
      dry-run: ${{ inputs.dry-run }} # if true, delete tag after Release creation & 60s later.
      nuget-push: false
      release-upload: false
    secrets: inherit
```

Change the release title format (default `v{0}`, here without a prefix).

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: git tag you want create. (sample 1.0.0)"
        required: true
      dry-run:
        description: "dry_run: true will never create release/nuget."
        required: true
        default: false
        type: boolean

jobs:
  create-release:
    uses: TeamMoirai/GitHubActions/.github/workflows/create-release.yaml@master
    with:
      commit-id: ''
      tag: ${{ inputs.tag }}
      dry-run: ${{ inputs.dry-run }}
      nuget-push: false
      release-upload: false
      release-format: '{0}'
    secrets: inherit
```

Download other workflow's artifacts to upload to release assets.

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: git tag you want create. (sample 1.0.0)"
        required: true
      dry-run:
        description: "dry_run: true will never create release/nuget."
        required: true
        default: false
        type: boolean

jobs:
  create-release:
    uses: TeamMoirai/GitHubActions/.github/workflows/create-release.yaml@master
    with:
      commit-id: ''
      tag: ${{ inputs.tag }}
      dry-run: ${{ inputs.dry-run }}
      nuget-push: false
      release-upload: true
      release-asset-path: |
        ./FooBar/win-amd64/FooBar.pdb
        ./FooBar/win-arm64/FooBar.pdb
      download-run-id: '123456789' # specify run id to download artifacts from.
    secrets: inherit
```

Build .NET then create release. `create-release` will push nuget packages.

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: git tag you want create. (sample 1.0.0)"
        required: true
      dry-run:
        description: "dry_run: true will never create release/nuget."
        required: true
        default: false
        type: boolean

jobs:
  build-dotnet:
    runs-on: ubuntu-24.04
    timeout-minutes: 3
    defaults:
      run:
        working-directory: ./Sandbox
    steps:
      - uses: actions/checkout@v4
      - uses: TeamMoirai/GitHubActions/.github/actions/setup-dotnet@master
      - run: dotnet build -c Release -p:Version=${{ inputs.tag }}
      - run: dotnet pack --no-build -c Release -p:Version=${{ inputs.tag }} -p:IncludeSymbols=true -p:SymbolPackageFormat=snupkg -o ./publish
      - name: upload artifacts
        uses: TeamMoirai/GitHubActions/.github/actions/upload-artifact@master
        with:
          name: nuget
          path: ./Sandbox/publish
          retention-days: 1

  create-release:
    needs: [build-dotnet]
    uses: TeamMoirai/GitHubActions/.github/workflows/create-release.yaml@master
    with:
      commit-id: ''
      tag: ${{ inputs.tag }}
      dry-run: ${{ inputs.dry-run }}
      nuget-push: true
      release-upload: false
    secrets: inherit                 # to allow workflow to access NUGET_KEY secret
```

Build .NET and Unity, then create release. `create-release` will push nuget packages and upload unitypackage to release assets.

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: git tag you want create. (sample 1.0.0)"
        required: true
      dry-run:
        description: "dry_run: true will never create release/nuget."
        required: true
        default: false
        type: boolean

jobs:
  update-packagejson:
    if: ${{ github.actor != 'dependabot[bot]' }}
    permissions:
      actions: read
      contents: write
    uses: TeamMoirai/GitHubActions/.github/workflows/update-packagejson.yaml@master
    with:
      file-path: |
        ./Sandbox/Sandbox.Unity/Assets/Plugins/Foo/package.json
        ./Sandbox/Sandbox.Unity/Assets/Plugins/Foo.Plugin/package.json
        ./Sandbox/Sandbox.Godot/addons/Foo/plugin.cfg
        ./Sandbox/Directory.Build.props
      tag: ${{ inputs.tag }}
      use-bot-token: false # false to use GITHUB_TOKEN, true to use GitHub App token
      dry-run: false

  build-dotnet:
    runs-on: ubuntu-24.04
    timeout-minutes: 3
    defaults:
      run:
        working-directory: ./Sandbox
    steps:
      - uses: actions/checkout@v4
      - uses: TeamMoirai/GitHubActions/.github/actions/setup-dotnet@master
      - run: dotnet build -c Release -p:Version=${{ inputs.tag }}
      - run: dotnet pack --no-build -c Release -p:Version=${{ inputs.tag }} -p:IncludeSymbols=true -p:SymbolPackageFormat=snupkg -o ./publish
      - name: upload artifacts
        uses: TeamMoirai/GitHubActions/.github/actions/upload-artifact@master
        with:
          name: nuget
          path: ./Sandbox/publish
          retention-days: 1

  build-unity:
    needs: [update-packagejson]
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - run: echo ${{ needs.update-packagejson.outputs.sha }}
      - uses: actions/checkout@v4
        with:
          ref: ${{ needs.update-packagejson.outputs.sha }}
      # Store artifacts.
      - uses: TeamMoirai/GitHubActions/.github/actions/upload-artifact@master
        with:
          name: Sandbox.Unity.unitypackage
          path: ./Sandbox/Sandbox.Unity/output/Sandbox.Unity.unitypackage
          if-no-files-found: error
      - uses: TeamMoirai/GitHubActions/.github/actions/upload-artifact@master
        with:
          name: Sandbox.Unity.Plugin.unitypackage
          path: ./Sandbox/Sandbox.Unity/output/Sandbox.Unity.Plugin.unitypackage
          if-no-files-found: error

  create-release:
    needs: [update-packagejson, build-dotnet, build-unity]
    uses: TeamMoirai/GitHubActions/.github/workflows/create-release.yaml@master
    with:
      commit-id: ${{ needs.update-packagejson.outputs.sha }}
      tag: ${{ inputs.tag }}
      dry-run: ${{ inputs.dry-run }}
      nuget-push: true
      release-upload: true
      release-asset-path: |
        ./Sandbox.Unity.unitypackage/Sandbox.Unity.unitypackage
        ./Sandbox.Unity.Plugin.unitypackage/Sandbox.Unity.Plugin.unitypackage
        ./nuget/ClassLibrary.${{ inputs.tag }}.nupkg
        ./nuget/ClassLibrary.${{ inputs.tag }}.snupkg
    secrets: inherit                 # to allow workflow to access NUGET_KEY secret

  cleanup:
    if: ${{ needs.update-packagejson.outputs.is-branch-created == 'true' }}
    needs: [update-packagejson]
    permissions:
      contents: write
    uses: TeamMoirai/GitHubActions/.github/workflows/clean-packagejson-branch.yaml@master
    with:
      branch: ${{ needs.update-packagejson.outputs.branch-name }}
```

## dd-event-post

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/dd-event-post.yaml)

Post an event to Datadog. By default it posts a Pull Request merged event. All inputs are customizable.

Required secrets.

| SecretKey | Description |
| ---- | ---- |
| `DD_API_KEY` | Datadog API key for posting events |

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `title` | string | Optional | Event title |
| `text` | string | Optional | Event text |
| `event` | string | Optional | Event type (default: `pr-merged`) |
| `additional-tags` | string | Optional | Additional tags, space separated. example: `tag1:value1 tag2:value2` |
| `alert-type` | string | Optional | Alert type: error, warning, info, success, etc. (default: `info`) |

**Sample usage**

```yaml
name: PR Merged

on:
  pull_request:
    types: [closed]

jobs:
  post:
    if: ${{ github.event.pull_request.merged == true }}
    uses: TeamMoirai/GitHubActions/.github/workflows/dd-event-post.yaml@master
    secrets: inherit
```

## increment-version

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/increment-version.yaml)

Increment a version by major / minor / patch and generate a new version string. Mainly used for the [post-release workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/_post-release.yaml).

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `tag` | string | ✅ | Base version string (sample `1.0.0`) |
| `type` | string | ✅ | Increment type: `major` / `minor` / `patch` |
| `ref` | string | Optional | Checkout ref |
| `prefix` | string | Optional | Version prefix (sample `v` → `v1.0.0`) |
| `suffix` | string | Optional | Version suffix (sample `-dev` → `1.0.1-dev`) |

| Output | Description |
| ---- | ---- |
| `version` | New incremented version string |

**Sample usage**

Following workflow will increment patch version from released tag and update specified package.json, plugin.cfg and Directory.Build.props files with new version with `-dev` suffix.

```yaml
name: Post Release

on:
  release:
    types: [published]

jobs:
  new-version:
    permissions:
      actions: read
      contents: read
    uses: TeamMoirai/GitHubActions/.github/workflows/increment-version.yaml@master
    with:
      ref: ${{ github.event.repository.default_branch }}
      tag: ${{ github.ref_name }} # tag value will here. 1.2.1
      type: patch
      suffix: "-dev"

  update-packagejson:
    needs: [new-version]
    permissions:
      actions: read
      contents: write
    uses: TeamMoirai/GitHubActions/.github/workflows/update-packagejson.yaml@master
    with:
      ref: ${{ github.event.repository.default_branch }}
      file-path: |
        ./Sandbox/Sandbox.Unity/Assets/Plugins/Foo/package.json
        ./Sandbox/Sandbox.Unity/Assets/Plugins/Foo.Plugin/package.json
        ./Sandbox/Sandbox.Godot/addons/Foo/plugin.cfg
        ./Sandbox/Directory.Build.props
      tag: ${{ needs.new-version.outputs.version }}
      use-bot-token: false # false to use GITHUB_TOKEN, true to use GitHub App token
      dry-run: false
```

## prevent-github-change

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/prevent-github-change.yaml)

Prevent pull requests from fork repositories from changing the `.github` yaml / yml files (the workflow watches those paths on the master branch itself, and can also be reused via `workflow_call` for custom paths). The check fails when a fork PR touches the protected files.

**Sample usage**

```yaml
name: Prevent github change
on:
  pull_request:
    paths:
      - ".github/**/*.yaml"
      - ".github/**/*.yml"

jobs:
  detect:
    permissions:
      contents: read
    uses: TeamMoirai/GitHubActions/.github/workflows/prevent-github-change.yaml@master
```

## stale-issue

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/stale-issue.yaml)

Mark stale issues and PRs. Based on [actions/stale](https://github.com/actions/stale): issues/PRs inactive for 180 days get the `stale` label and are closed 30 days later; items labeled `wip` are exempt and the label is removed on new activity.

**Sample usage**

```yaml
name: "Close stale issues"

on:
  schedule:
    - cron: "0 0 * * *"

jobs:
  stale:
    permissions:
      contents: read
      pull-requests: write
      issues: write
    uses: TeamMoirai/GitHubActions/.github/workflows/stale-issue.yaml@master
```

## update-packagejson

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/update-packagejson.yaml)

Update `package.json` (Unity UPM), `plugin.cfg` (Godot) and `Directory.Build.props` with the specified version, supporting multi-line paths, then commit. Mainly used for UPM and Godot plugin release workflows.

Required secrets (when `use-bot-token` is true).

| SecretKey | Description |
| ---- | ---- |
| `ACTIONBOT_APPID` | GitHub App ID for bot token authentication |
| `ACTIONBOT_PRIVATE_KEY` | GitHub App private key for bot token authentication |

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `file-path` | string | ✅ | File paths to update. Multi-line supported. Supported files are `package.json`, `plugin.cfg` and `Directory.Build.props` |
| `tag` | string | ✅ | Version to write (sample `1.0.0`) |
| `dry-run` | boolean | ✅ | If true, commit/push to the `test-release/{tag}` branch instead of the current branch |
| `ref` | string | Optional | Checkout ref (default: current ref) |
| `require-validation` | boolean | Optional (default: true) | Validate the version with [validate-tag](#validate-tag) first |
| `use-bot-token` | boolean | Optional (default: false) | If true, use a GitHub App token for git authentication |
| `dotnet-run-path` | string | Optional | Additional `dotnet run` project paths (multi-line). Arguments are always `--version "{tag}"` |

| Output | Description |
| ---- | ---- |
| `sha` | Git commit SHA after the version has changed |
| `branch-name` | Created branch name (`test-release/{tag}` for dry-run) |
| `is-branch-created` | Whether a branch was created (`true` / `false`) |

Consider using a GitHub App token when your repository restricts direct pushes to the default branch.

```yaml
jobs:
  use-bot-token:
    permissions:
      actions: read
      contents: write
    uses: TeamMoirai/GitHubActions/.github/workflows/update-packagejson.yaml@master
    with:
      file-path: ./Sandbox/Sandbox.Unity/Assets/Plugins/Foo/package.json
      tag: ${{ inputs.tag }}
      use-bot-token: true # <-- Use GitHub App token
      dry-run: ${{ inputs.dry-run }}
```

If you want to run `dotnet run` during the workflow, specify the `dotnet-run-path` input. Arguments are always `--version "{tag}"`.

```yaml
jobs:
  update-packagejson:
    permissions:
      actions: read
      contents: write
    uses: TeamMoirai/GitHubActions/.github/workflows/update-packagejson.yaml@master
    with:
      file-path: ./Sandbox/Sandbox.Unity/Assets/Plugins/Foo/package.json
      # you can write multi path.
      dotnet-run-path: |
        ./Sandbox/ConsoleApp/ConsoleApp.csproj
      tag: ${{ inputs.tag }}
      use-bot-token: false
      dry-run: ${{ inputs.dry-run }}
```

**Sample usage**

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: git tag you want create. (sample 1.0.0)"
        required: true
      dry-run:
        description: "dry_run: true will never create release/nuget."
        required: true
        default: false
        type: boolean

jobs:
  update-packagejson:
    permissions:
      actions: read
      contents: write
    uses: TeamMoirai/GitHubActions/.github/workflows/update-packagejson.yaml@master
    with:
      # you can write multi path.
      file-path: |
        ./Sandbox/Sandbox.Unity/Assets/Plugins/Foo/package.json
        ./Sandbox/Sandbox.Godot/addons/Foo/plugin.cfg
        ./Sandbox/Directory.Build.props
      tag: ${{ inputs.tag }}
      use-bot-token: false # false to use GITHUB_TOKEN, true to use GitHub App token
      dry-run: ${{ inputs.dry-run }}

  build-unity:
    needs: [update-packagejson]
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ needs.update-packagejson.outputs.sha }}  # use updated package.json

  # use clean-packagejson-branch.yaml to delete dry-run branch.
  cleanup:
    if: ${{ needs.update-packagejson.outputs.is-branch-created == 'true' }}
    needs: [update-packagejson]
    permissions:
      contents: write
    uses: TeamMoirai/GitHubActions/.github/workflows/clean-packagejson-branch.yaml@master
    with:
      branch: ${{ needs.update-packagejson.outputs.branch-name }}
```

## benchmark-loader

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/benchmark-loader.yaml)
> · [Config spec](README.BENCHMARK.md)

Benchmark dispatch entry point (Loader mode). First checks whether the actor is allowed to run benchmarks via [benchmark-runnable](#benchmark-runnable), then converts the loader config YAML into a `{benchmarkName, branch, config}` matrix to dispatch benchmarks for multiple branches. The GitHub Actions `schedule` event only triggers on the default branch, which is why multi-branch benchmarks go through the loader config.

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `benchmark-name-prefix` | string | ✅ | Benchmark name prefix |
| `benchmark-config-path` | string | ✅ | Loader config YAML file path |

| Output | Description |
| ---- | ---- |
| `is-benchmarkable` | Whether the actor is authorized to run benchmarks (`true` / `false`) |
| `matrix` | Generated `{include: [{benchmarkName, branch, config}]}` matrix JSON |

**Sample usage**

```yaml
jobs:
  load:
    uses: TeamMoirai/GitHubActions/.github/workflows/benchmark-loader.yaml@master
    with:
      benchmark-name-prefix: benchmark
      benchmark-config-path: .github/benchmark-loader.yaml
    secrets: inherit

  execute:
    needs: [load]
    if: ${{ needs.load.outputs.is-benchmarkable == 'true' }}
    strategy:
      matrix: ${{ fromJson(needs.load.outputs.matrix) }}
    uses: TeamMoirai/GitHubActions/.github/workflows/benchmark-execute.yaml@master
    with:
      benchmark-name: ${{ matrix.benchmarkName }}
      benchmark-config-path: ${{ matrix.config }}
      branch: ${{ matrix.branch }}
    secrets: inherit
```

## benchmark-execute

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/benchmark-execute.yaml)
> · [Config spec](README.BENCHMARK.md)

Run benchmarks on Azure Dev Center (ADE) virtual machines: converts the benchmark config YAML into a matrix, then for each matrix entry creates VMs, installs .NET / apt packages, clones the repository, starts the Server and runs the Client, reporting progress on the PR / Issue via [benchmark-progress-comment](#benchmark-progress-comment). See [README.BENCHMARK.md](README.BENCHMARK.md) for the config file format.

Required secrets: `AZURE_OIDC_CLIENTID`, `AZURE_OIDC_TENANTID`, `AZURE_OIDC_SUBSCRIPTIONID`, `BENCHMARK_VM_SSH_KEY` (see [Required Secrets](#-required-secrets)).

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `benchmark-name` | string | ✅ | Name of the benchmark environment |
| `benchmark-config-path` | string | ✅ | Benchmark config YAML file path |
| `branch` | string | ✅ | Branch name to checkout |
| `benchmark-catalog` | string | Optional (default: `pulumi`) | Benchmark catalog name |
| `benchmark-definition-name` | string | Optional (default: `Benchmark`) | Benchmark catalog's definition name |
| `benchmark-devcenter` | string | Optional (default: `ade-devcenter-jp`) | Benchmark devcenter name |
| `benchmark-environment` | string | Optional (default: `benchmark`) | Benchmark environment name |
| `benchmark-project` | string | Optional (default: `ade-project-jp`) | Benchmark project name |

## benchmark-cleanup

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/benchmark-cleanup.yaml)

Scheduled (hourly) cleanup of failed or expired benchmark environments (Azure ADE). Can also be triggered manually via `workflow_call` or `workflow_dispatch`. Expired environments are always deleted regardless of `state`.

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `state` | string | Optional (default: `Failed`) | Deletion target benchmark state: `Failed` / `Succeeded` / `All` |
| `try-redeploy` | boolean | Optional (default: false) | Try redeploy before deletion |
| `no-delete` | boolean | Optional (default: false) | Skip deletion, only update the environment |

## actions-timeline

> [See workflow](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/actions-timeline.yaml)

Show the job timeline on the workflow page (wrapper of [Kesin11/actions-timeline](https://github.com/Kesin11/actions-timeline)).

| Secret | Required | Description |
| ---- | ---- | ---- |
| `github-token` | ✅ | GitHub API token |

**Sample usage**

```yaml
jobs:
  timeline:
    needs: [build]
    permissions:
      contents: read
    uses: TeamMoirai/GitHubActions/.github/workflows/actions-timeline.yaml@master
    secrets:
      github-token: ${{ secrets.GITHUB_TOKEN }}
```

# 🛠️ TeamMoiraiActions CLI

A CLI tool used internally by the reusable workflows (.NET console app, source in [src/TeamMoiraiActions](https://github.com/TeamMoirai/GitHubActions/tree/master/src/TeamMoiraiActions)). Workflows prefer the prebuilt binaries shipped in this repository (`actions/Linux-X64/`, `actions/Linux-ARM64/`) and fall back to `dotnet run` when the binary is not found:

```bash
dotnet run --project ./src/TeamMoiraiActions/TeamMoiraiActions.csproj --no-launch-profile -- <subcommand> [args]
```

Running in CI requires the `GH_REPO` and `GH_TOKEN` environment variables.

| Subcommand | Description |
| ---- | ---- |
| `delete-branch` | Delete a Git branch |
| `update-version` | Update versions in specified files (`package.json`, `plugin.cfg`, `Directory.Build.props`) and commit |
| `increment-version` | Increment a version by major / minor / patch with optional prefix and suffix |
| `validate-tag` | Validate and normalize a tag (see below) |
| `validate-file-exists` | Validate that files exist for glob path patterns |
| `validate-nupkg-exists` | Validate that NuGet packages exist for glob path patterns |
| `create-release` | Create a GitHub Release and upload assets |
| `nuget-push` | Push NuGet packages |
| `benchmark-loader2matrix` | Convert a loader config YAML into GitHub Actions matrix JSON |
| `benchmark-config2matrix` | Convert a benchmark config YAML into GitHub Actions matrix JSON |
| `create-dummy` | Create dummy files for testing |

## validate-tag

> [See implementation](https://github.com/TeamMoirai/GitHubActions/blob/master/src/TeamMoiraiActions/Commands/ValidateTagCommand.cs)

Validate that a tag is newer than the latest release tag. Called internally by the [create-release](#create-release) and [update-packagejson](#update-packagejson) workflows.

**Command line usage**

```bash
dotnet run --project ./src/TeamMoiraiActions/TeamMoiraiActions.csproj --no-launch-profile -- validate-tag --tag "1.0.0" --require-validation
```

| Argument | Description |
| ---- | ---- |
| `--tag` | Git tag to validate. (sample `1.0.0`). A leading `v` is stripped. |
| `--require-validation` | When omitted the tag is only normalized, not compared. When set, exits 1 if the tag is older than the latest release. |

**Outputs**

| Name | Description |
| ---- | ---- |
| `tag` | The tag as supplied. |
| `normalized-tag` | The tag with any `v` prefix removed. |

Version comparison handles segment-wise numeric ordering (`1.0.9` vs `1.0.10`) and pre-release ordering (`alpha < beta < preview < rc < release`).

# 🎬 Composite Actions

Reference the composite actions below with `uses: TeamMoirai/GitHubActions/.github/actions/<action>@master`.

## benchmark-progress-comment

> [See action](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/benchmark-progress-comment/action.yaml)

Post and update benchmark progress comments (running / success / failed / cancelled) on a PR or Issue. Only works in event contexts that have `github.event.issue.number` (Issue / PR comments).

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `comment` | string | ✅ | Comment to be posted |
| `state` | string | ✅ | Benchmark state: `running` / `success` / `failed` / `cancelled` (selects the title icon) |
| `title` | string | ✅ | Title of the comment |
| `update` | string | ✅ | `true` edits your last comment, `false` posts a new one |

## benchmark-runnable

> [See action](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/benchmark-runnable/action.yaml)

Check if a GitHub user is allowed to run benchmarks.
Mainly used for benchmark CI workflows.

> [!NOTE]
> This action is a workaround for the current `github.event.comment.author_association` inconsistent behavior.
> `github.event.comment.author_association` should return `OWNER`, `MEMBER` or `COLLABORATOR` for organization members, however currently it returns `CONTRIBUTOR` even when the actor is an org member.
> It means `github.event.comment.author_association` can't be used to check if the actor is an org member == "benchmark command allowed user" or not.
> This action checks if the actor is benchmark-allowed by the file list at `.github/benchmark-allowed-users.txt`.
> One username per line; blank lines and lines starting with `#` are ignored, and matching is case-insensitive.
> The list file requires `actions/checkout` first. When the file is missing the action **denies** (fail closed) and emits a warning.

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `username` | string | ✅ | Username to check |
| `allowed-users-file` | string | Optional (default: `.github/benchmark-allowed-users.txt`) | Path, relative to the workspace, of the allowlist file |

| Output | Description |
| ---- | ---- |
| `authorized` | Whether the user is allowed to run benchmarks (`true` / `false`) |

**Sample usage**

```yaml
name: benchmark

jobs:
  # check if the actor is benchmarkable
  verify:
    if: ${{ github.event_name == 'workflow_dispatch' || contains(github.event.comment.body, '/benchmark') }}
    outputs:
      is-benchmarkable: ${{ steps.is-benchmarkable.outputs.authorized }} # true or false
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      # the allowlist file requires the repository to be checked out
      - uses: actions/checkout@8e8c483db84b4bee98b60c0593521ed34d9990e8 # v6.0.1
      - name: Check actor is benchmarkable
        id: is-benchmarkable
        uses: TeamMoirai/GitHubActions/.github/actions/benchmark-runnable@master
        with:
          username: ${{ github.actor }}
          allowed-users-file: .github/benchmark-allowed-users.txt # default, can be omitted

  # run benchmark
  benchmark:
    needs: [verify]
    if: ${{ needs.verify.outputs.is-benchmarkable == 'true' }}
    environment: benchmark # required for Azure login
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - run: echo "run benchmark"
```

## check-metas

> [See action](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/check-metas/action.yaml)

Check that Unity .meta files are not generated (i.e. no uncommitted .meta files).
Mainly used for Unity CI workflows.

| Input | Type | Required | Description |
| ---- | ---- | ---- | ---- |
| `directory` | string | ✅ | Working directory to check |
| `exit-on-error` | string | Optional (default: `true`) | Fail the step when a .meta is detected |

| Output | Description |
| ---- | ---- |
| `meta-exists` | Whether an uncommitted .meta file exists (`true` / `false`) |

**Sample usage**

```yaml
name: build-debug

on:
  push:
    branches:
      - main

jobs:
  build-unity:
    name: "Build Unity package"
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      - uses: actions/checkout@v4
      # Any action that creates a .meta without committing it.
      - name: Unity Build
        run: touch ./Sandbox/Sandbox.Unity/Assets/Scene1.unity.meta
      - name: Check all .meta is committed
        uses: TeamMoirai/GitHubActions/.github/actions/check-metas@master
        with:
          directory: ./Sandbox/Sandbox.Unity
```

## checkout

> [See action](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/checkout/action.yaml)

Wrapper of [actions/checkout](https://github.com/actions/checkout/tree/main) to offer centrally managed checkout with SHA pinning, forcing `persist-credentials: false` to avoid leftover credentials.

**Sample usage**

```yaml
name: build-debug

on:
  push:
    branches:
      - main

jobs:
  build-unity:
    name: "Build Unity package"
    runs-on: ubuntu-24.04
    timeout-minutes: 15
    steps:
      # - uses: actions/checkout@v4
      - uses: TeamMoirai/GitHubActions/.github/actions/checkout@master
      # Any action that creates a .meta without committing it.
      - name: Unity Build
        run: touch ./Sandbox/Sandbox.Unity/Assets/Scene1.unity.meta
      - name: Check all .meta is committed
        uses: TeamMoirai/GitHubActions/.github/actions/check-metas@master
        with:
          directory: ./Sandbox/Sandbox.Unity
```

## download-artifact

> [See action](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/download-artifact/action.yaml)

Wrapper of [actions/download-artifact](https://github.com/actions/download-artifact/tree/main) to offer default values and consistent action versioning. Mainly used for release artifacts. Supports `name`, `path`, `pattern`, `merge-multiple`, `github-token`, `repository`, `run-id` inputs.

> [!TIP]
> See [upload-artifact](#upload-artifact) for upload.

**Sample usage**

```yaml
name: build-debug

on:
  push:
    branches:
      - main

jobs:
  # must prepare upload-artifact

  download-artifact:
    needs: [upload-artifact]
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: TeamMoirai/GitHubActions/.github/actions/download-artifact@master
        with:
          name: my-artifact
      - name: Display structure of downloaded files
        run: ls -R
```

## setup-dotnet

> [See action](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/setup-dotnet/action.yaml)

Wrapper of [actions/setup-dotnet](https://github.com/actions/setup-dotnet) to offer default values, consistent action versioning and environment variables. Mainly used for .NET CI workflows.

By default installs .NET 6.0.x – 10.0.x (override with `dotnet-version`, e.g. `9.0.x`) and configures `DOTNET_*` and other .NET environment variables (`skip-env: true` skips them). The `dotnet-quality` input is also supported.

**Sample usage**

```yaml
name: build-debug

on:
  push:
    branches:
      - main

jobs:
  dotnet-build:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - uses: TeamMoirai/GitHubActions/.github/actions/setup-dotnet@master
```

## unity-builder

> [See action](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/unity-builder/action.yaml)

Wrapper of [game-ci/unity-builder](https://github.com/game-ci/unity-builder) to build Unity projects for different platforms. Supports `targetPlatform`, `unityVersion` (default `auto`, read from ProjectSettings/ProjectVersion.txt), `projectPath`, `buildMethod`, `customParameters` and `versioning` inputs.

**Sample usage**

```yaml
name: build-debug

on:
  push:
    branches:
      - main

jobs:
  build-unity:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      # execute scripts/Export Package
      # /opt/Unity/Editor/Unity -quit -batchmode -nographics -silent-crashes -logFile -projectPath . -executeMethod PackageExporter.Export
      - name: Build Unity (.unitypackage)
        uses: TeamMoirai/GitHubActions/.github/actions/unity-builder@master
        with:
          projectPath: src/MyProject.Unity
          unityVersion: "2020.3.33f1"
          targetPlatform: StandaloneLinux64
          buildMethod: PackageExporter.Export
          versioning: None
```

## upload-artifact

> [See action](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/upload-artifact/action.yaml)

Wrapper of [actions/upload-artifact](https://github.com/actions/upload-artifact/tree/main) to offer default values and consistent action versioning. Mainly used for release artifacts.

Difference from upstream: `if-no-files-found` defaults to `error` (upstream is `warn`).

> [!TIP]
> See [download-artifact](#download-artifact) for download.

**Sample usage**

```yaml
name: build-debug

on:
  push:
    branches:
      - main

jobs:
  upload-artifact:
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - uses: actions/checkout@v4
      - run: mkdir -p path/to/artifact
      - run: echo hello > path/to/artifact/world.txt
      - uses: TeamMoirai/GitHubActions/.github/actions/upload-artifact@master
        with:
          name: my-artifact
          path: path/to/artifact/world.txt
```

# 🤝 Special Thanks

This project is based on **Cysharp**'s [Actions](https://github.com/Cysharp/Actions) with modifications.

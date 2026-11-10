# GitHub Actions

> OSS 仓库使用的 GitHub Actions **可复用工作流**（Reusable Workflows）与**复合操作**（Composite Actions）集合。
> 涵盖版本管理、发布（NuGet / UPM / Godot）、Unity / .NET CI 与基准测试调度等场景。
>
> 在自己的仓库中通过 `uses: TeamMoirai/GitHubActions/.github/workflows/<工作流>.yaml@master` 调用可复用工作流，
> 通过 `uses: TeamMoirai/GitHubActions/.github/actions/<操作>@master` 调用复合操作。

[![actions lint](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_actions-lint.yaml/badge.svg)](https://github.com/TeamMoirai/GitHubActions/actions/workflows/_actions-lint.yaml)
[![English](https://img.shields.io/badge/README-English-blue)](https://github.com/TeamMoirai/GitHubActions/blob/master/README_EN.md)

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

- [🔑 必需密钥](#-%E5%BF%85%E9%9C%80%E5%AF%86%E9%92%A5)
- [♻️ 可复用工作流](#-%E5%8F%AF%E5%A4%8D%E7%94%A8%E5%B7%A5%E4%BD%9C%E6%B5%81)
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
- [🎬 复合操作](#-%E5%A4%8D%E5%90%88%E6%93%8D%E4%BD%9C)
  - [benchmark-progress-comment](#benchmark-progress-comment)
  - [benchmark-runnable](#benchmark-runnable)
  - [check-metas](#check-metas)
  - [checkout](#checkout)
  - [download-artifact](#download-artifact)
  - [setup-dotnet](#setup-dotnet)
  - [unity-builder](#unity-builder)
  - [upload-artifact](#upload-artifact)
- [🤝 特别鸣谢](#-%E7%89%B9%E5%88%AB%E9%B8%A3%E8%B0%A2)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

# 🔑 必需密钥

部分工作流需要在仓库设置中配置 GitHub Secrets。请前往 **Settings → Secrets and variables → Actions** 进行添加。

| 密钥名称 | 使用方 | 说明 |
| ---- | ---- | ---- |
| `NUGET_KEY` | `create-release` | NuGet.org 的 API 密钥，用于推送包（仅在 `nuget-push: true` 时使用） |
| `DD_API_KEY` | `dd-event-post` | Datadog 的 API 密钥，用于发送事件 |
| `ACTIONBOT_APPID` | `update-packagejson` | GitHub App ID，用于机器人令牌认证 |
| `ACTIONBOT_PRIVATE_KEY` | `update-packagejson` | GitHub App 私钥，用于机器人令牌认证 |
| `AZURE_OIDC_CLIENTID` | `benchmark-cleanup`、`benchmark-execute` | Azure AD 应用程序客户端 ID（OIDC 登录） |
| `AZURE_OIDC_TENANTID` | `benchmark-cleanup`、`benchmark-execute` | Azure AD 租户 ID（OIDC 登录） |
| `AZURE_OIDC_SUBSCRIPTIONID` | `benchmark-cleanup`、`benchmark-execute` | Azure 订阅 ID（OIDC 登录） |
| `BENCHMARK_VM_SSH_KEY` | `benchmark-execute` | 用于连接基准测试虚拟机的 SSH 私钥 |

> [!NOTE]
> 密钥仅在使用对应的工作流功能时才需要。例如，`NUGET_KEY` 仅在 `create-release` 传入 `nuget-push: true` 时才需要。

> [!TIP]
> 调用可复用工作流时，使用 `secrets: inherit` 将仓库密钥传递给被调用的工作流。

# ♻️ 可复用工作流

以下工作流均通过 `workflow_call` 触发，可在任意仓库中引用：

```yaml
jobs:
  <job-name>:
    uses: TeamMoirai/GitHubActions/.github/workflows/<workflow>.yaml@master
    with:
      # 输入参数
    secrets: inherit
```

## clean-packagejson-branch

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/clean-packagejson-branch.yaml)

删除指定的 GitHub 分支。主要用于清理由 [update-packagejson](#update-packagejson) 工作流创建的分支。为防止误删，该操作有以下限制：

1. 分支不是默认分支。
2. 分支由 github-actions[bot] 创建并提交。

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `branch` | string | ✅ | 要删除的分支名 |

| 输出 | 说明 |
| ---- | ---- |
| `branch-deleted` | 分支是否已被删除（`true` / `false`） |

**使用示例**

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

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/create-release.yaml)

创建 GitHub Release，并可选推送 NuGet 包、上传发布资产。主要用于 NuGet 和 Unity 的发布工作流。

必需密钥。

| 密钥名称 | 使用条件 | 说明 |
| ---- | ---- | ---- |
| `NUGET_KEY` | `with.nuget-push` 为 true | 推送 nupkg、snupkg 到 NuGet.org 所需的密钥 |

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `tag` | string | ✅ | 要创建的 git tag（示例 `1.0.0`） |
| `commit-id` | string | ✅ | 创建 Release 与 tag 时 checkout 的 commit ID，留空使用当前 ref |
| `dry-run` | boolean | ✅ | 为 true 时不实际上传，Release 创建 60 秒后连同 tag 一起删除 |
| `require-validation` | boolean | 可选（默认 true） | 为 true 时 tag 校验失败会使工作流失败 |
| `release-format` | string | 可选（默认 `v{0}`） | Release 标题格式，如 `Ver.{0}` → `Ver.1.0.0`、`{0}` → 不带前缀 |
| `release-upload` | boolean | 可选（默认 false） | 为 true 时将 `release-asset-path` 上传到 Release 资产 |
| `release-asset-path` | string | 可选 | 要上传的资产路径列表（换行分隔） |
| `download-run-id` | string | 可选 | 从指定 workflow run 下载产物（默认当前 run） |
| `nuget-push` | boolean | 可选（默认 false） | 为 true 时使用 `NUGET_KEY` 推送 nupkg、snupkg |
| `nuget-path` | string | 可选 | NuGet 包路径 glob 列表（换行分隔） |

> [!WARNING]
> `nuget-push` 与 `nuget-path` 在工作流中已标记为 **DEPRECATED**，建议改为在工作流中自行实现 NuGet Trusted Publishing 推送步骤。现有的 API Key 推送方式仍可使用。

**使用示例**

仅创建 Release。

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: 要创建的 git tag（示例 1.0.0）"
        required: true
      dry-run:
        description: "dry_run: true 则不会创建 release/nuget"
        required: true
        default: false
        type: boolean

jobs:
  create-release:
    uses: TeamMoirai/GitHubActions/.github/workflows/create-release.yaml@master
    with:
      commit-id: ''
      tag: ${{ inputs.tag }}
      dry-run: ${{ inputs.dry-run }} # 为 true 时，Release 创建后 60 秒删除 tag
      nuget-push: false
      release-upload: false
    secrets: inherit
```

自定义 Release 标题格式（默认 `v{0}`，此处改为不带前缀）。

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: 要创建的 git tag（示例 1.0.0）"
        required: true
      dry-run:
        description: "dry_run: true 则不会创建 release/nuget"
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

下载其他工作流的产物并上传到 Release 资产。

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: 要创建的 git tag（示例 1.0.0）"
        required: true
      dry-run:
        description: "dry_run: true 则不会创建 release/nuget"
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
      download-run-id: '123456789' # 指定要下载产物的运行 ID
    secrets: inherit
```

构建 .NET 然后创建 Release。`create-release` 将推送 NuGet 包。

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: 要创建的 git tag（示例 1.0.0）"
        required: true
      dry-run:
        description: "dry_run: true 则不会创建 release/nuget"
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
    secrets: inherit                 # 允许工作流访问 NUGET_KEY 密钥
```

构建 .NET 和 Unity，然后创建 Release。`create-release` 将推送 NuGet 包并上传 unitypackage 到 Release 资产。

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: 要创建的 git tag（示例 1.0.0）"
        required: true
      dry-run:
        description: "dry_run: true 则不会创建 release/nuget"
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
      use-bot-token: false # false 使用 GITHUB_TOKEN，true 使用 GitHub App 令牌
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
      # 存储产物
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
    secrets: inherit                 # 允许工作流访问 NUGET_KEY 密钥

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

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/dd-event-post.yaml)

向 Datadog 发送事件。默认发送 Pull Request 合并事件，所有输入均可自定义。

必需密钥。

| 密钥名称 | 说明 |
| ---- | ---- |
| `DD_API_KEY` | Datadog 的 API 密钥，用于发送事件 |

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `title` | string | 可选 | 事件标题 |
| `text` | string | 可选 | 事件正文 |
| `event` | string | 可选 | 事件类型（默认 `pr-merged`） |
| `additional-tags` | string | 可选 | 附加 tag，空格分隔（示例 `tag1:value1 tag2:value2`） |
| `alert-type` | string | 可选 | 告警类型：error / warning / info / success 等（默认 `info`） |

**使用示例**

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

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/increment-version.yaml)

将指定版本号按 major / minor / patch 递增，生成新版本号。主要用于[发布后工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/_post-release.yaml)。

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `tag` | string | ✅ | 基准版本号（示例 `1.0.0`） |
| `type` | string | ✅ | 递增类型：`major` / `minor` / `patch` |
| `ref` | string | 可选 | checkout 的 ref |
| `prefix` | string | 可选 | 版本号前缀（示例 `v` → `v1.0.0`） |
| `suffix` | string | 可选 | 版本号后缀（示例 `-dev` → `1.0.1-dev`） |

| 输出 | 说明 |
| ---- | ---- |
| `version` | 递增后的新版本号 |

**使用示例**

以下工作流将从已发布的 tag 递增补丁版本号，并使用带 `-dev` 后缀的新版本更新指定的 package.json、plugin.cfg 和 Directory.Build.props 文件。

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
      tag: ${{ github.ref_name }} # tag 值将在此处。1.2.1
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
      use-bot-token: false # false 使用 GITHUB_TOKEN，true 使用 GitHub App 令牌
      dry-run: false
```

## prevent-github-change

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/prevent-github-change.yaml)

阻止来自 fork 仓库的 Pull Request 修改 `.github` 目录下的 yaml / yml 文件（该工作流自身监听 master 分支的对应路径，也可通过 `workflow_call` 在自定义路径上复用）。检测到 fork PR 触达受保护文件时使检查失败。

**使用示例**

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

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/stale-issue.yaml)

标记过期的 Issue 和 PR。基于 [actions/stale](https://github.com/actions/stale)：180 天无活动标记 `stale`，再过 30 天关闭；带 `wip` 标签的豁免，有新活动时移除标记。

**使用示例**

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

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/update-packagejson.yaml)

使用指定版本号更新 `package.json`（Unity UPM）、`plugin.cfg`（Godot）和 `Directory.Build.props`，支持多行路径，然后提交。主要用于 UPM 和 Godot 插件发布工作流。

必需密钥（当 `use-bot-token` 为 true 时）。

| 密钥名称 | 说明 |
| ---- | ---- |
| `ACTIONBOT_APPID` | GitHub App ID，用于机器人令牌认证 |
| `ACTIONBOT_PRIVATE_KEY` | GitHub App 私钥，用于机器人令牌认证 |

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `file-path` | string | ✅ | 要更新版本的文件路径，支持多行。支持 `package.json`、`plugin.cfg`、`Directory.Build.props` |
| `tag` | string | ✅ | 要写入的版本号（示例 `1.0.0`） |
| `dry-run` | boolean | ✅ | 为 true 时提交/推送到 `test-release/{tag}` 分支，而不是当前分支 |
| `ref` | string | 可选 | checkout 的 ref（默认当前 ref） |
| `require-validation` | boolean | 可选（默认 true） | 是否先通过 [validate-tag](#validate-tag) 校验版本号 |
| `use-bot-token` | boolean | 可选（默认 false） | 为 true 时使用 GitHub App 令牌进行 git 认证 |
| `dotnet-run-path` | string | 可选 | 额外执行的 `dotnet run` 项目路径（多行），参数始终为 `--version "{tag}"` |

| 输出 | 说明 |
| ---- | ---- |
| `sha` | 版本更新后的 commit SHA |
| `branch-name` | 创建的分支名（dry-run 时为 `test-release/{tag}`） |
| `is-branch-created` | 是否创建了分支（`true` / `false`） |

当仓库限制了对默认分支的直接推送时，建议使用 GitHub App 令牌。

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
      use-bot-token: true # <-- 使用 GitHub App 令牌
      dry-run: ${{ inputs.dry-run }}
```

如果需要在更新版本的同时运行 `dotnet run`，可以指定 `dotnet-run-path` 输入参数。参数始终为 `--version "{tag}"`。

```yaml
jobs:
  update-packagejson:
    permissions:
      actions: read
      contents: write
    uses: TeamMoirai/GitHubActions/.github/workflows/update-packagejson.yaml@master
    with:
      file-path: ./Sandbox/Sandbox.Unity/Assets/Plugins/Foo/package.json
      # 可以写多个路径
      dotnet-run-path: |
        ./Sandbox/ConsoleApp/ConsoleApp.csproj
      tag: ${{ inputs.tag }}
      use-bot-token: false
      dry-run: ${{ inputs.dry-run }}
```

**使用示例**

```yaml
name: Build-Release

on:
  workflow_dispatch:
    inputs:
      tag:
        description: "tag: 要创建的 git tag（示例 1.0.0）"
        required: true
      dry-run:
        description: "dry_run: true 则不会创建 release/nuget"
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
      # 可以写多个路径
      file-path: |
        ./Sandbox/Sandbox.Unity/Assets/Plugins/Foo/package.json
        ./Sandbox/Sandbox.Godot/addons/Foo/plugin.cfg
        ./Sandbox/Directory.Build.props
      tag: ${{ inputs.tag }}
      use-bot-token: false # false 使用 GITHUB_TOKEN，true 使用 GitHub App 令牌
      dry-run: ${{ inputs.dry-run }}

  build-unity:
    needs: [update-packagejson]
    runs-on: ubuntu-24.04
    steps:
      - uses: actions/checkout@v4
        with:
          ref: ${{ needs.update-packagejson.outputs.sha }}  # 使用更新后的 package.json

  # 使用 clean-packagejson-branch.yaml 删除 dry-run 分支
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

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/benchmark-loader.yaml)
> · [配置说明](README.BENCHMARK.md)

基准测试调度入口（Loader 模式）。先通过 [benchmark-runnable](#benchmark-runnable) 校验 actor 是否被允许运行基准测试，再将 Loader 配置 YAML 转换为 `{benchmarkName, branch, config}` 矩阵，用于为多个分支派发基准测试。由于 GitHub Actions 的 `schedule` 事件只在默认分支触发，多分支基准测试需要通过 Loader 配置实现。

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `benchmark-name-prefix` | string | ✅ | 基准测试名称前缀 |
| `benchmark-config-path` | string | ✅ | Loader 配置 YAML 路径 |

| 输出 | 说明 |
| ---- | ---- |
| `is-benchmarkable` | actor 是否被允许运行基准测试（`true` / `false`） |
| `matrix` | 生成的 `{include: [{benchmarkName, branch, config}]}` 矩阵 JSON |

**使用示例**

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

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/benchmark-execute.yaml)
> · [配置说明](README.BENCHMARK.md)

在 Azure Dev Center（ADE）虚拟机上运行基准测试：先将 Benchmark 配置 YAML 转换为矩阵，再为每个矩阵项创建 VM、安装 .NET / apt 依赖、克隆仓库、启动 Server、运行 Client，并通过 [benchmark-progress-comment](#benchmark-progress-comment) 在 PR / Issue 上报告进度。配置文件格式详见 [README.BENCHMARK.md](README.BENCHMARK.md)。

必需密钥：`AZURE_OIDC_CLIENTID`、`AZURE_OIDC_TENANTID`、`AZURE_OIDC_SUBSCRIPTIONID`、`BENCHMARK_VM_SSH_KEY`（见[必需密钥](#-%E5%BF%85%E9%9C%80%E5%AF%86%E9%92%A5)）。

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `benchmark-name` | string | ✅ | 基准测试环境名称 |
| `benchmark-config-path` | string | ✅ | Benchmark 配置 YAML 路径 |
| `branch` | string | ✅ | 要 checkout 的分支名 |
| `benchmark-catalog` | string | 可选（默认 `pulumi`） | 基准测试 catalog 名称 |
| `benchmark-definition-name` | string | 可选（默认 `Benchmark`） | catalog 中的 definition 名称 |
| `benchmark-devcenter` | string | 可选（默认 `ade-devcenter-jp`） | devcenter 名称 |
| `benchmark-environment` | string | 可选（默认 `benchmark`） | environment 名称 |
| `benchmark-project` | string | 可选（默认 `ade-project-jp`） | project 名称 |

## benchmark-cleanup

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/benchmark-cleanup.yaml)

定时（每小时）清理失败或过期的基准测试环境（Azure ADE）。也可通过 `workflow_call` 或 `workflow_dispatch` 手动触发。无论 `state` 取值如何，过期的环境总是会被删除。

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `state` | string | 可选（默认 `Failed`） | 清理目标状态：`Failed` / `Succeeded` / `All` |
| `try-redeploy` | boolean | 可选（默认 false） | 删除前尝试重新部署 |
| `no-delete` | boolean | 可选（默认 false） | 只更新环境、不删除 |

## actions-timeline

> [查看工作流](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/workflows/actions-timeline.yaml)

在 workflow 页面展示各 job 的时间线（[Kesin11/actions-timeline](https://github.com/Kesin11/actions-timeline) 的封装）。

| Secret | 必填 | 说明 |
| ---- | ---- | ---- |
| `github-token` | ✅ | 用于调用 GitHub API 的 token |

**使用示例**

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

可复用工作流内部使用的 CLI 工具（.NET 控制台应用，源码位于 [src/TeamMoiraiActions](https://github.com/TeamMoirai/GitHubActions/tree/master/src/TeamMoiraiActions)）。工作流优先使用仓库内随版本更新的预编译二进制（`actions/Linux-X64/`、`actions/Linux-ARM64/`），找不到二进制时回退到 `dotnet run`：

```bash
dotnet run --project ./src/TeamMoiraiActions/TeamMoiraiActions.csproj --no-launch-profile -- <子命令> [参数]
```

在 CI 环境中运行需要设置 `GH_REPO` 与 `GH_TOKEN` 环境变量。

| 子命令 | 说明 |
| ---- | ---- |
| `delete-branch` | 删除指定 Git 分支 |
| `update-version` | 将指定文件（`package.json`、`plugin.cfg`、`Directory.Build.props`）的版本更新为指定值并提交 |
| `increment-version` | 按 major / minor / patch 递增版本号，支持前缀与后缀 |
| `validate-tag` | 校验并归一化 tag（详见下文） |
| `validate-file-exists` | 校验 glob 路径模式下存在文件 |
| `validate-nupkg-exists` | 校验 glob 路径模式下存在 NuGet 包 |
| `create-release` | 创建 GitHub Release 并上传资产 |
| `nuget-push` | 推送 NuGet 包 |
| `benchmark-loader2matrix` | 将 Loader 配置 YAML 转换为 GitHub Actions matrix JSON |
| `benchmark-config2matrix` | 将 Benchmark 配置 YAML 转换为 GitHub Actions matrix JSON |
| `create-dummy` | 创建用于测试的虚拟文件 |

## validate-tag

> [查看实现](https://github.com/TeamMoirai/GitHubActions/blob/master/src/TeamMoiraiActions/Commands/ValidateTagCommand.cs)

验证 tag 是否比最新的 release tag 更新。在 [create-release](#create-release) 与 [update-packagejson](#update-packagejson) 工作流内部调用。

**命令行用法**

```bash
dotnet run --project ./src/TeamMoiraiActions/TeamMoiraiActions.csproj --no-launch-profile -- validate-tag --tag "1.0.0" --require-validation
```

| 参数 | 说明 |
| ---- | ---- |
| `--tag` | 要验证的 git tag（示例 `1.0.0`）。以 `v` 开头时会被剥离。 |
| `--require-validation` | 省略时只归一化 tag、不做比较；加上后若 tag 比最新 release 旧则以退出码 1 失败。 |

**输出**

| 名称 | 说明 |
| ---- | ---- |
| `tag` | 传入的原始 tag。 |
| `normalized-tag` | 剥离 `v` 前缀后的 tag。 |

版本比较支持 `1.0.9` 与 `1.0.10` 这类按段数值比较，以及 `alpha < beta < preview < rc < 正式版` 的预发布顺序。

# 🎬 复合操作

以下复合操作通过 `uses: TeamMoirai/GitHubActions/.github/actions/<操作>@master` 引用。

## benchmark-progress-comment

> [查看操作](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/benchmark-progress-comment/action.yaml)

在 PR / Issue 上发布并更新基准测试进度评论（运行中 / 成功 / 失败 / 取消）。仅在存在 `github.event.issue.number` 的事件上下文（Issue / PR 评论）中生效。

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `comment` | string | ✅ | 评论内容 |
| `state` | string | ✅ | 基准测试状态：`running` / `success` / `failed` / `cancelled`（决定评论标题图标） |
| `title` | string | ✅ | 评论标题 |
| `update` | string | ✅ | `true` 时编辑自己上一条评论，`false` 时发表新评论 |

## benchmark-runnable

> [查看操作](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/benchmark-runnable/action.yaml)

检查 GitHub 用户是否被允许运行基准测试。
主要用于基准测试 CI 工作流。

> [!NOTE]
> 此操作是针对当前 `github.event.comment.author_association` 不一致行为的变通方案。
> `github.event.comment.author_association` 对于组织成员应该返回 `OWNER`、`MEMBER` 或 `COLLABORATOR`，但目前即使 actor 是组织成员也会返回 `CONTRIBUTOR`。
> 这意味着 `github.event.comment.author_association` 无法用于检查 actor 是否为组织成员（即"基准测试命令允许的用户"）。
> 此操作通过 `.github/benchmark-allowed-users.txt` 中定义的文件名单检查 actor 是否被允许运行基准测试。
> 每行一个用户名，空行与 `#` 开头的注释行会被忽略，匹配不区分大小写。
> 名单文件需先 `actions/checkout` 才能读取；文件不存在时**拒绝**放行（fail closed）并输出 warning。

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `username` | string | ✅ | 要检查的用户名 |
| `allowed-users-file` | string | 可选（默认 `.github/benchmark-allowed-users.txt`） | 允许用户名单文件路径（相对于工作区） |

| 输出 | 说明 |
| ---- | ---- |
| `authorized` | 用户是否被允许运行基准测试（`true` / `false`） |

**使用示例**

```yaml
name: benchmark

jobs:
  # 检查 actor 是否可以运行基准测试
  verify:
    if: ${{ github.event_name == 'workflow_dispatch' || contains(github.event.comment.body, '/benchmark') }}
    outputs:
      is-benchmarkable: ${{ steps.is-benchmarkable.outputs.authorized }} # true 或 false
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      # 名单文件需要先检出仓库
      - uses: actions/checkout@8e8c483db84b4bee98b60c0593521ed34d9990e8 # v6.0.1
      - name: Check actor is benchmarkable
        id: is-benchmarkable
        uses: TeamMoirai/GitHubActions/.github/actions/benchmark-runnable@master
        with:
          username: ${{ github.actor }}
          allowed-users-file: .github/benchmark-allowed-users.txt # 默认值，可省略

  # 运行基准测试
  benchmark:
    needs: [verify]
    if: ${{ needs.verify.outputs.is-benchmarkable == 'true' }}
    environment: benchmark # Azure 登录所需
    runs-on: ubuntu-24.04
    timeout-minutes: 10
    steps:
      - run: echo "run benchmark"
```

## check-metas

> [查看操作](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/check-metas/action.yaml)

检查 Unity 的 .meta 文件是否未被生成（即是否有未提交的 .meta 文件）。
主要用于 Unity CI 工作流。

| 输入 | 类型 | 必填 | 说明 |
| ---- | ---- | ---- | ---- |
| `directory` | string | ✅ | 检查的工作目录 |
| `exit-on-error` | string | 可选（默认 `true`） | 检测到 .meta 时是否使步骤失败 |

| 输出 | 说明 |
| ---- | ---- |
| `meta-exists` | 是否存在未提交的 .meta 文件（`true` / `false`） |

**使用示例**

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
      # 任何在未提交时创建 .meta 的操作
      - name: Unity Build
        run: touch ./Sandbox/Sandbox.Unity/Assets/Scene1.unity.meta
      - name: Check all .meta is committed
        uses: TeamMoirai/GitHubActions/.github/actions/check-metas@master
        with:
          directory: ./Sandbox/Sandbox.Unity
```

## checkout

> [查看操作](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/checkout/action.yaml)

[actions/checkout](https://github.com/actions/checkout/tree/main) 的封装，通过 SHA 固定上游版本，提供集中管理的 checkout，并强制 `persist-credentials: false` 以避免凭据残留。

**使用示例**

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
      # 任何在未提交时创建 .meta 的操作
      - name: Unity Build
        run: touch ./Sandbox/Sandbox.Unity/Assets/Scene1.unity.meta
      - name: Check all .meta is committed
        uses: TeamMoirai/GitHubActions/.github/actions/check-metas@master
        with:
          directory: ./Sandbox/Sandbox.Unity
```

## download-artifact

> [查看操作](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/download-artifact/action.yaml)

[actions/download-artifact](https://github.com/actions/download-artifact/tree/main) 的封装，提供默认值和一致的操作版本管理。主要用于发布产物。支持 `name`、`path`、`pattern`、`merge-multiple`、`github-token`、`repository`、`run-id` 等输入。

> [!TIP]
> 上传请参见 [upload-artifact](#upload-artifact)。

**使用示例**

```yaml
name: build-debug

on:
  push:
    branches:
      - main

jobs:
  # 必须先准备 upload-artifact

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

> [查看操作](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/setup-dotnet/action.yaml)

[actions/setup-dotnet](https://github.com/actions/setup-dotnet) 的封装，提供默认值、一致的操作版本管理和环境变量。主要用于 .NET CI 工作流。

默认安装 .NET 6.0.x – 10.0.x（可通过 `dotnet-version` 覆盖，例如 `9.0.x`），并配置 `DOTNET_*` 等 .NET 环境变量（`skip-env: true` 可跳过）。另支持 `dotnet-quality` 输入。

**使用示例**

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

> [查看操作](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/unity-builder/action.yaml)

[game-ci/unity-builder](https://github.com/game-ci/unity-builder) 的封装，为不同平台构建 Unity 项目。支持 `targetPlatform`、`unityVersion`（默认 `auto`，从 ProjectSettings/ProjectVersion.txt 读取）、`projectPath`、`buildMethod`、`customParameters`、`versioning` 输入。

**使用示例**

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
      # 执行 scripts/Export Package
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

> [查看操作](https://github.com/TeamMoirai/GitHubActions/blob/master/.github/actions/upload-artifact/action.yaml)

[actions/upload-artifact](https://github.com/actions/upload-artifact/tree/main) 的封装，提供默认值和一致的操作版本管理。主要用于发布产物。

与上游的差异：`if-no-files-found` 默认值为 `error`（上游为 `warn`）。

> [!TIP]
> 下载请参见 [download-artifact](#download-artifact)。

**使用示例**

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

# 🤝 特别鸣谢

该项目基于 **Cysharp** 的 [Actions](https://github.com/Cysharp/Actions) 修改。

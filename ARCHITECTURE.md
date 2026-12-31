# Architecture

## Overview

This repository holds the things `@wezzcoetzee`'s other repositories share: default community health files and two reusable GitHub Actions workflows that test and release macOS apps. Nothing here is built or deployed. GitHub and the calling repositories read it straight from `main`. Usage and workflow inputs are in [README.md](README.md).

## Topology

```mermaid
flowchart LR
  subgraph shared [".github repository"]
    H["Community files and templates"]
    CI["macos-ci.yml"]
    REL["macos-release.yml"]
    OWN["actionlint.yml"]
  end
  APP["App repository"]
  OTHER["Repository without its own files"]
  CACHE[("Actions cache<br/>per app repository")]
  API["GitHub compare API"]
  GHR["App's GitHub Releases"]

  OTHER -- "inherits defaults" --> H
  APP -- "calls on PR" --> CI
  APP -- "calls on version tag" --> REL
  CI -- "lists changed files" --> API
  CI -- "restores and saves builds" --> CACHE
  REL -- "restores and saves builds" --> CACHE
  REL -- "publishes DMG and ZIP" --> GHR
  OWN -- "checks changes to" --> shared
```

| Part | Job | Where |
|---|---|---|
| Community files and templates | Defaults for repositories that don't define their own | [SECURITY.md](SECURITY.md), [SUPPORT.md](SUPPORT.md), [PR template](.github/PULL_REQUEST_TEMPLATE.md), [issue forms](.github/ISSUE_TEMPLATE) |
| macOS CI | Check the PR title, decide whether to test, then lint and test a SwiftPM or XcodeGen app and any Bun code beside it | [macos-ci.yml](.github/workflows/macos-ci.yml) |
| macOS release | Run the app's build script and publish the files | [macos-release.yml](.github/workflows/macos-release.yml) |
| Own checks | Lint workflow files, for this repository only | [actionlint.yml](.github/workflows/actionlint.yml) |

## Main flow

A pull request in an app repository, with default inputs. A separate `title` job, not shown, checks the PR title alongside this. The release workflow is a single job: require a tag, build with the app's script, then create the release or replace its assets.

```mermaid
sequenceDiagram
  participant App as "App repository"
  participant Changes as "changes job (Ubuntu)"
  participant API as "Compare API"
  participant Test as "test job (macOS)"
  participant Cache as "Actions cache"

  App->>Changes: "workflow_call"
  Changes->>API: "compare base and head"
  API-->>Changes: "changed files"
  alt "every file is ignored"
    Changes-->>Test: "run = false"
    Test-->>App: "skipped, required check passes"
  else "anything else changed, or the list is unknown"
    Changes-->>Test: "run = true"
    Test->>Test: "lint if .swift-format exists"
    Test->>Test: "Bun lint, typecheck and tests if bun.lock exists"
    Test->>Cache: "restore"
    Test->>Test: "swift test (swift build if no tests), or xcodegen and xcodebuild test"
    Test->>Cache: "save"
    Test-->>App: "pass or fail"
  end
```

## Boundaries and constraints

- **A merge to `main` is a release.** Callers that use `@main` get workflow changes on their next run, with no staging step. A broken workflow breaks their CI or releases at once. [actionlint](.github/workflows/actionlint.yml) checks syntax and shell, not behaviour, so try behaviour changes from a caller pointed at the branch.
- **The `test` and `title` job IDs are part of the public interface.** Callers can require checks named after them, such as `macos / test`. Renaming one leaves their pull requests waiting on a check that never reports.
- **Skip inside the workflow, not at the trigger.** A workflow filtered out by a trigger-level `paths-ignore` never reports, which blocks a required check. A skipped job counts as passing.
- **Uncertainty should run the tests.** The matcher runs them when it has no base commit, the API fails or the diff reaches 300 files. This does not cover the `changes` job itself failing: `test` is then skipped, so a required `test` check alone does not catch it.
- **Lint runs before the cache restore.** The other order would lint restored `.build/` and `.derivedData/` contents.
- **The app owns packaging and signing.** The release workflow is given no Apple credentials; it publishes whatever the app's build command writes.
- **Release runs are never cancelled.** A newer CI run on the same ref cancels the older one, but a release is left to finish.

## Key decisions

| Chosen | Rejected | Why |
|---|---|---|
| Two reusable workflows | A copy in each app | Apps need only a few lines of caller YAML ([#8](https://github.com/wezzcoetzee/.github/pull/8), [#11](https://github.com/wezzcoetzee/.github/pull/11)) |
| Detect the project type from `project.yml`, and Bun code from `bun.lock` | Required inputs | Every app can use the same caller ([#11](https://github.com/wezzcoetzee/.github/pull/11)) |
| Lint only when `.swift-format` exists | One shared style for all apps | Most apps had hundreds to thousands of warnings, and a surprise mass reformat would hit open branches ([#11](https://github.com/wezzcoetzee/.github/pull/11)) |
| A `changes` job that lists ignored paths | Trigger-level `paths-ignore`, or a list of allowed paths | Required checks still report, and an ignore list suits single-app repositories ([#13](https://github.com/wezzcoetzee/.github/pull/13)) |
| Skip docs-only changes by default | Opt-in skipping | No caller had opted in, so docs-only changes waited for a macOS runner ([#17](https://github.com/wezzcoetzee/.github/pull/17)) |

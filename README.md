# .github

Default [community health files](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file) for all repositories under [`@wezzcoetzee`](https://github.com/wezzcoetzee).

## What's Included

| File | Purpose |
|------|---------|
| `SECURITY.md` | Vulnerability disclosure policy |
| `SUPPORT.md` | How to get help |
| `LICENSE` | MIT License |
| `.github/PULL_REQUEST_TEMPLATE.md` | Default PR template |
| `.github/ISSUE_TEMPLATE/` | Bug report and feature request forms |
| `.github/dependabot.yml` | Automated dependency updates |
| `.github/workflows/` | Reusable macOS CI and release workflows, plus this repo's own linting |

GitHub uses the community health files and issue/PR templates as defaults for repositories that don't define their own. Workflows, Dependabot configuration and the license are not inherited. The actionlint workflow only runs in this repository.

## macOS CI

Add `.github/workflows/ci.yml` to an app repository to lint and test every pull request and check its title:

```yaml
name: CI

on:
  pull_request:

jobs:
  macos:
    uses: wezzcoetzee/.github/.github/workflows/macos-ci.yml@main
```

The reusable workflow needs no configuration. On `macos-26` it detects the project type: a repository with a `project.yml` is an XcodeGen app, generated and tested with `xcodebuild test` using the scheme named by `project.yml`'s `name:` and ad-hoc signing, and anything else runs `swift test`, or `swift build` when the package has no test target. Linting is opt-in: commit a `.swift-format` configuration and the workflow runs `swift format lint --strict` before testing. Use the `runner` input to pick a different macOS runner.

A repository with a `bun.lock` at its root also runs `bun run lint`, `bun run typecheck` and `bun test` first, so its `package.json` needs `lint` and `typecheck` scripts. If the Swift code isn't at the root, point `package-path` at it:

```yaml
  macos:
    uses: wezzcoetzee/.github/.github/workflows/macos-ci.yml@main
    with:
      package-path: dock
```

### PR titles

The `title` job fails when a pull request's title doesn't follow [Conventional Commits](https://www.conventionalcommits.org): `type(scope): short description`, with an optional scope. The types are `feat`, `fix`, `refactor`, `perf`, `docs`, `test`, `build`, `ci`, `chore`, `style` and `revert`. It runs on Ubuntu and covers docs-only changes too.

After fixing a title, choose **Re-run failed jobs**, which reads the new title. To block merging on it, require the `macos / title` check.

### Skip docs-only changes

By default, `paths-ignore` skips the macOS `test` job when every changed file matches `**/*.md`, `docs`, `LICENSE`, `.gitignore`, or `.editorconfig`. Override `paths-ignore` to customize the list, or set `paths-ignore: none` to always run `test`:

```yaml
  macos:
    uses: wezzcoetzee/.github/.github/workflows/macos-ci.yml@main
    with:
      paths-ignore: |
        **/*.md
        docs
        LICENSE
```

```mermaid
flowchart LR
  E["PR or push"] --> X{"paths-ignore enabled?"}
  X -- no --> T["test"]
  X -- yes --> C["changes<br/>compare API"] --> M{"every file ignored?"}
  M -- no --> T
  M -- yes --> S["test skipped<br/>required check passes"]
```

- A pattern that names a directory covers everything inside it: `docs` matches `docs/setup/install.md`. `**` spans directories, while `*` and `?` stay within one segment, so use `**/*.md` rather than `*.md` to match Markdown in every folder. Blank lines and `#` comments are ignored.
- A rename counts at both its old and new path.
- When the answer is unknown, the tests run: manual runs, pushes that create a branch, API errors and diffs of 300+ files (the compare API's limit).
- Use this input rather than a trigger-level `paths-ignore:`. A workflow skipped by its trigger never reports, so a required `macos / test` check would block the PR. A skipped job reports success.
- The `changes` job runs on `ubuntu-latest` unless `paths-ignore` is set to `none` (or empty).

| Input | Default | Purpose |
|---|---|---|
| `runner` | `macos-26` | Choose a macOS runner with the app's required Xcode/Swift version. |
| `package-path` | `.` | Directory holding `Package.swift` or `project.yml`, relative to the repository root. |
| `paths-ignore` | `**/*.md`, `docs`, `LICENSE`, `.gitignore`, `.editorconfig` | Globs, one per line. Skip the tests when every changed file matches one. Set to `none` to always run. |

## macOS releases

Add `.github/workflows/release.yml` to an app repository to build and publish a GitHub Release when you push a version tag:

```yaml
name: Release

on:
  push:
    tags: ["v*"]

jobs:
  release:
    permissions:
      contents: write
    uses: wezzcoetzee/.github/.github/workflows/macos-release.yml@main
```

The reusable workflow checks out the caller's tag on `macos-26`, sets `VERSION` to the tag without its leading `v`, and runs `./make-app.sh "$VERSION"`. It publishes `dist/*.dmg` and `dist/*.zip` with generated release notes. Each artifact pattern must match a file, and filenames must be unique. Rerunning a tag replaces matching assets on its existing release without changing its notes or prerelease status. The workflow rejects branch runs.

The app's build script owns packaging and signing. Notchivity's script already ad-hoc signs its app before packaging, so it needs no Apple credentials. Ad-hoc signing does not notarise the app or remove Gatekeeper's first-launch checks.

| Input | Default | Purpose |
|---|---|---|
| `runner` | `macos-26` | Choose a macOS runner with the app's required Xcode/Swift version. |
| `setup-command` | Empty | Install tools or select an installed Xcode before building. |
| `build-command` | `./make-app.sh "$VERSION"` | Build, sign and package using the app's own script. |
| `artifacts` | `dist/*.dmg` and `dist/*.zip` | Newline-separated file globs relative to the repository root. |
| `prerelease` | `false` | Mark a newly created release as a prerelease. |

For an XcodeGen app that only produces a DMG, override the defaults on the calling job:

```yaml
    with:
      setup-command: brew install xcodegen
      build-command: ./scripts/build-dmg.sh
      artifacts: dist/*.dmg
```

Build and setup commands run from the repository root and receive `VERSION` in their environment. Scripts must use it if the app version should match the tag. Callers can pin the reusable workflow to a commit SHA instead of tracking `main`. No `secrets: inherit` is needed for ad-hoc builds; the caller's `contents: write` permission allows release publishing.

# Releasing Bob

Releases are built from version tags by `.github/workflows/release.yml`. Pushing a `v*` tag builds the compiler for five platforms, publishes the `bob-lang` package to npm and creates a GitHub Release with the binaries attached.

## Steps

1. Make sure `main` builds and `make test` passes.
2. Update `"version"` in `npm/package.json` (for example, `0.2.0`). The workflow does not check that it matches the tag, so do this by hand.
3. Move the entries under `Unreleased` in [CHANGELOG.md](CHANGELOG.md) into a new heading such as `## [0.2.0] - 2026-12-20`, and leave an empty `Unreleased` section at the top.
4. Commit those changes through a pull request and merge it.
5. Tag the merge commit and push the tag:

   ```sh
   git tag v0.2.0
   git push origin v0.2.0
   ```

6. On GitHub, open **Actions** and check that "Release and Publish npm Package" succeeds. Then check the release page.
7. npm stages the publish rather than making it live. Approve it with two-factor authentication: on npmjs.com, open `bob-lang`, go to the **Staged Packages** tab and click **Approve**, or run `npm stage list bob-lang` and then `npm stage approve <id>`. Then check `npm view bob-lang version`.

## What the workflow builds

| Platform | Binary | Runner |
|---|---|---|
| macOS arm64 and x64 | `bobc-darwin-arm64`, `bobc-darwin-x64` | `macos-latest` (Apple Silicon; x64 is cross-compiled with Clang) |
| Linux x64 | `bobc-linux-x64` | `ubuntu-latest` |
| Linux arm64 | `bobc-linux-arm64` | `ubuntu-latest` |
| Windows x64 | `bobc-win32-x64.exe` | `windows-latest` |

The npm wrapper (`npm/index.js`) picks the right binary for the user's platform. Windows on ARM uses the x64 binary through emulation.

## Requirements

- An `NPM_TOKEN` repository secret with publish rights to `bob-lang`.
- The workflow can also be started by hand (`workflow_dispatch`). Left empty, it only builds and checks the package. With `release_tag` set to an existing tag, it also creates or updates that tag's GitHub Release and attaches the binaries, but still does not publish to npm. Use this if a tag's npm publish worked but its GitHub Release did not.

## Rules

- Do not move, reuse or delete a tag once its release is published. If a release needs fixing, publish a new version.
- `v0.1.0` was tagged on 2026-11-15, but both release runs were cancelled, so nothing was published. To release it, re-run the workflow for that tag from the **Actions** tab. Because nothing was published under it, deleting and re-creating that one tag on a newer commit is also fine.

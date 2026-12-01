# Contributing to Hogs

## Develop

```sh
swift test
swift run Hogs               # runs without a bundle: no notifications or Launch at Login
scripts/install.sh           # builds, installs and opens /Applications/Hogs.app as X.Y.Z-dev+<sha>
scripts/build-app.sh 1.2.3   # builds dist/Hogs.app and dist/hogs-1.2.3.zip, signed ad hoc
```

## Releases

Releases happen when asked, not on every push. `scripts/release` picks the next version from [conventional commits](https://www.conventionalcommits.org) since the last tag, moves the changelog's `[Unreleased]` lines under it, commits `chore(Release): X.Y.Z`, tags `vX.Y.Z` and pushes. Pass a version (`scripts/release 1.0.0`) to choose it yourself, or `--dry-run` to see what it would do.

| Commit                                  | Release |
| --------------------------------------- | ------- |
| `feat!:` or a `BREAKING CHANGE:` footer | major   |
| `feat:`                                 | minor   |
| `fix:`, `perf:`, `revert:`              | patch   |

Pull requests and pushes to `main` run the tests and `swift format lint`. A `feat`, `fix` or `perf` commit must add a line under `[Unreleased]` in `CHANGELOG.md`, and a pull request fails without one unless it has the `no-changelog` label or the commit says `[skip changelog]`.

The tag runs the release workflow: it builds and signs `Hogs.app`, publishes a GitHub release with `hogs-X.Y.Z.zip`, its `SHA256SUMS` and the changelog section as notes. [starzonmyarmz/homebrew-tap](https://github.com/starzonmyarmz/homebrew-tap) then renders `packaging/hogs.rb` from the release within the hour, or right away when its Update workflow is run.

It needs these repository secrets:

- `SIGNING_CERT_P12`: the base64-encoded code signing certificate and key
- `SIGNING_CERT_PASSWORD`: the password for that `.p12`

Keep signing with the same certificate: macOS ties Launch at Login and notification permissions to it.

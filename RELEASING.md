# Releasing

Releases are built by GitHub Actions ([`.github/workflows/build.yml`](.github/workflows/build.yml)).
Pushing a version tag builds Windows, macOS and Linux zips, runs the checks, and creates a draft release.

## Steps

1. Make sure `main` is green: the latest Build run on the Actions tab passed.
2. Bump the version in `CMakeLists.txt`:
   ```cmake
   project(Stack5150 VERSION 0.2.0 LANGUAGES C CXX)
   ```
   `main` only accepts changes through pull requests whose builds pass, so commit this on a branch,
   open a pull request, and merge it once the checks are green.
3. Update your local `main`, then tag the merged commit and push the tag:
   ```
   git switch main
   git pull
   git tag -a v0.2.0 -m "Stack 5150 0.2.0"
   git push origin v0.2.0
   ```
   `-a` makes an annotated tag, which stores its own message, who made it and when.
   Tags are not covered by the `main` rules, so this push works directly.
   The tag must be `v` plus the exact version from `CMakeLists.txt`, or the build stops with an error.
4. Wait for the Build run for the tag to finish (about 15–30 minutes).
5. Open the draft on the [Releases page](https://github.com/Michael-cpp/stack-5150/releases).
   Rewrite the generated notes for players: what sounds or works differently, and anything they need to do.
6. Click **Publish release**.

For a test build that should not be the "latest" release, add a suffix: `v0.2.0-beta.1`.
It is marked as a pre-release. The version in `CMakeLists.txt` stays `0.2.0`.

## Choosing the version number

Versions are `MAJOR.MINOR.PATCH`:

- **PATCH** (`0.2.1`): bug fixes only.
- **MINOR** (`0.3.0`): new features or sound changes.
- **MAJOR** (`1.0.0`): first stable release, then changes that break saved projects or presets.

## Never change after the first release

- `PLUGIN_CODE` and `PLUGIN_MANUFACTURER_CODE` in `CMakeLists.txt`. DAWs identify the plugin by them; changing them breaks every saved project that uses it.
- Parameter IDs (`"pre"`, `"low"`, `"presence"` and so on). Saved sessions and presets refer to them. Add new IDs instead of renaming old ones.
- Published tags. If a release is broken, fix it and release the next PATCH version.

## If something goes wrong

- **Build failed for the tag:** fix it on `main`, then delete the tag and push it again:
  ```
  git tag -d v0.2.0
  git push origin :refs/tags/v0.2.0
  ```
  This is fine only while the release is still a draft that nobody has downloaded.
- **Release job failed because a draft already exists:** delete the old draft on the Releases page, then re-run the failed job from the Actions tab.

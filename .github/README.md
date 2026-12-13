# PixelBoard (afsozer fork)

Personal fork of [Akshayykadam/PixelBoard](https://github.com/Akshayykadam/PixelBoard), a Gboard enhancement mod adding Gemini Rambler natural voice typing, AI Writing Tools, extended clipboard controls, Material 3 Expressive styling, and custom themes without root.

This fork keeps the upstream feature set intact and focuses on clean side-by-side installation, self-signed update checks, and low-maintenance upstream tracking. For the full feature list, screenshots, and Gboard usage guide, see the [upstream README](https://github.com/afsozer/PixelBoard/blob/main/README.md).

## Differences from Upstream

- **Separate package name (`com.afsozer.pixelboard`):** Moves the patched app off `com.akshaykadam.pixelboard` so self-signed builds install alongside both stock Gboard and upstream PixelBoard. The package ID is defined once in [`Constants.kt`](https://github.com/afsozer/PixelBoard/blob/main/pixelboard-patches/patches/src/main/kotlin/com/akshaykadam/pixelboard/patches/shared/Constants.kt) and forwarded to the extension as `BuildConfig.PATCHED_PACKAGE_NAME`. The launcher name stays **PixelBoard**.
- **Fork-targeted in-app updater:** Points `BuildConfig.UPDATE_REPO_SLUG` and `BuildConfig.PATCH_REPOSITORY_URL` at `afsozer/PixelBoard` so update checks never offer upstream APKs signed with a different key. An HTTP 404 response from the GitHub Releases API is treated as up to date rather than an error.
- **Automated daily upstream sync:** [`.github/workflows/sync-upstream.yml`](https://github.com/afsozer/PixelBoard/blob/main/.github/workflows/sync-upstream.yml) merges `Akshayykadam/PixelBoard@main` daily, gates pushes on `:patches:test` and `:patches:buildAndroid`, tracks conflicts in a single deduplicated `upstream-sync` issue, and closes that issue automatically once `main` is back in sync.
- **Local build helper and locale-safe tests:** [`tools/build-mpp.sh`](https://github.com/afsozer/PixelBoard/blob/main/tools/build-mpp.sh) wraps the Gradle build with JDK 17, Android SDK, and GitHub Packages credentials, and extension unit tests pin the worker JVM locale to `en-US` so they pass on non-English machines.

## Downloads

Prebuilt APKs and Morphe patch bundles (`.mpp`) built from this fork are published on the [Releases](https://github.com/afsozer/PixelBoard/releases) page.

Because this fork uses its own package ID (`com.afsozer.pixelboard`) and signing key, it installs side by side with stock Gboard and upstream PixelBoard rather than upgrading them in place.

## Building Locally

Requires JDK 17, an Android SDK installation, and GitHub Packages read access (either through `gh auth` or `GITHUB_ACTOR` and `GITHUB_TOKEN`):

```bash
./tools/build-mpp.sh
```

The script compiles the Android patch bundle with `:patches:buildAndroid` and copies the resulting `.mpp` file to `patches/PixelBoard.mpp`. You can also pass custom Gradle tasks:

```bash
./tools/build-mpp.sh :patches:test :patches:buildAndroid
```

## License and Attribution

Licensed under the [GNU General Public License v3.0 (GPLv3)](https://github.com/afsozer/PixelBoard/blob/main/LICENSE), based on [PixelBoard](https://github.com/Akshayykadam/PixelBoard) by Akshay Kadam.

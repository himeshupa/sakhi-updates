# Sakhi updates

Update files for the Sakhi women's safety app. The app reads `update.json`
and offers the new version inside the app; there's no need to install again.

- `update.json`: the newest version and where its APKs are
- The APKs are in [Releases](https://github.com/himeshupa/sakhi-updates/releases), not in this repository:
  - `Sakhi-arm64.apk`: for most phones (64-bit)
  - `Sakhi-arm32.apk`: for older phones (32-bit)
  - `Sakhi.apk`: works on every phone (bigger)

New versions are published with `tools/release.sh` in the app's source.
Never put the source code or the signing key here.

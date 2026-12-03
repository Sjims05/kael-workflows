# kael-workflows

Shared GitHub Actions workflows for the KAEL home apps. Public on purpose: a public app can't call a workflow kept in
a private repo. Only build steps live here; every secret stays in the app's own repo and is handed in.

## tauri-release.yml

Builds a Tauri app for Windows (signed for its updater, with `latest.json`) and, optionally, Android (the APK, signed
with the app's release key), into a **draft** release with its notes from the app's `CHANGELOG.md`
(`## 1.2.0 (2026-12-03)` sections). Publishing the draft makes it the latest release.

The app's `.github/workflows/release.yml`:

```yaml
name: Release
on:
  push:
    tags: ['v*.*.0']          # a phase's release (.0); a patch only when chosen, by hand
  workflow_dispatch:
    inputs:
      tag:
        description: The version tag to build (v0.6.0)
        required: true
jobs:
  release:
    uses: Sjims05/kael-workflows/.github/workflows/tauri-release.yml@v1.1.0
    permissions:
      contents: write
    with:
      tag: ${{ inputs.tag || github.ref_name }}
      app: Melue
      android: true
      official-env: MELUE_RELEASE
      beside: Sjims05/tauri-plugin-native-audio
    secrets: inherit
```

Secrets in the app's repo: `TAURI_SIGNING_PRIVATE_KEY` (+ `_PASSWORD`); `KIT_TOKEN` when it uses private repos
(kael-kit): a fine-grained token with **Contents: read** on them; for Android `ANDROID_KEYSTORE_BASE64`,
`ANDROID_KEY_ALIAS`, `ANDROID_KEY_PASSWORD`, `ANDROID_STORE_PASSWORD`.

A **private** app (its releases can't be downloaded without signing in): `private-updates: true` makes `latest.json`
point at the files' API addresses, which the app's updater reads with the user's GitHub sign-in (kael-kit:
`github::private_update_endpoint`; the app's GitHub App needs **Contents: read**).

Versions: exact tags that never move (`v1.1.0`); an app names one and moves to a newer one on purpose. A change that
would break an app's call raises the first number (`v2.0.0`). (`v1` is the first version, without `private-updates`.)

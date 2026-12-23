# Fork desktop releases (macOS + Linux) — design

## Intent and why

Ryan's fork (`ryanpeach-android/super-productivity`) currently publishes **only an Android APK** on `v*`
tags (`build-android.yml`). The desktop app — the thing actually wanted — has no fork release path at
all: upstream's `build.yml` is disabled on the fork, and it cannot be re-enabled as-is, because every
one of its desktop jobs depends on credentials the fork does not and should not have.

The goal: on a `v*` tag, the fork produces **installable macOS and Linux desktop builds** and attaches
them to the fork's own GitHub Release, for **$0**. Windows is explicitly out of scope for now.

## Goals

- A `v*` tag on `fork` yields, on the same GitHub Release as the APK: macOS DMGs (arm64, x64) and
  Linux AppImage + `.deb`.
- Zero recurring cost: no store accounts, no paid certificates, no signing services.
- `workflow_dispatch` runs the same builds without needing a tag, as a downloadable workflow artifact.
- Re-running a job, or ordering differences between the APK job and the desktop jobs, never corrupts
  or fails the release.

## Non-goals

- Windows. Deferred; the workflow shape leaves room for a `windows` job later.
- Signing/notarization. A paid Apple Developer account is the only real fix and is not being bought.
- Snap store, Flathub, Mac App Store, Google Play publication.
- Auto-update feeds (`latest*.yml` / `.blockmap`): the app ships no updater, so these are noise.
- Replacing or re-enabling upstream's `build.yml`, `manual-build.yml`, or any other upstream-tracked
  workflow file except one minimal, clearly-marked idempotency patch to the fork's `build-android.yml`.

## Anti-goals (would mean this failed even if green)

- A workflow that needs a fork secret to succeed at all.
- A release whose macOS app cannot launch at all (unsigned arm64), silently shipped as "working".
- Diverging from upstream's desktop packaging config in ways that make the fork's builds stop
  representing the software.

## Constraints discovered

- `electron-builder.yaml` sets `mac.notarize: true`. `package.json` pins `electron-builder: ^26.16.1`,
  which resolves to **26.18.1**, where ([PR #10444](https://github.com/electron-userland/electron-builder/pull/10444))
  `notarize: true` is a **hard requirement**: no Apple credentials fails the build. The fork must pass
  `-c.mac.notarize=false`.
- ([PR #9822](https://github.com/electron-userland/electron-builder/pull/9822)) removed electron-builder's
  automatic ad-hoc fallback, so with no certificate it now signs nothing, and an unsigned arm64 app is
  killed by macOS ("app is damaged"). Ad-hoc signing (`mac.identity: "-"`, permitted since #9007) is the
  free path that at least yields a launchable app once quarantine is cleared.
- `electron-builder.yaml` already declares `publish: - github` for `mac` and `linux`, so packaging tries
  to talk to the release unless told `--publish never`. The fork must own asset naming and uploads, or a
  stray auto-published draft release appears.
- A release created by a workflow with `GITHUB_TOKEN` does **not** fire `release: published`
  (GitHub's anti-recursion rule), and `build-android.yml` already calls `gh release create` on `v*` with
  no existence check. Two tag-triggered workflows therefore race to create the same release.
- `macos-15` is an arm64 runner and cross-builds the x64 DMG by fetching the x64 Electron binary —
  same as upstream, so one macOS job covers both arches.
- Repo is public: GitHub-hosted runners (including macOS) and Release assets are unmetered.
  Measured cost of this design: **$0**.

## Approaches considered

**A. New fork-only workflow `build-desktop-fork.yml`** — tag-triggered, `mac` + `linux` jobs, attach
assets with `gh release upload --clobber`. No conflict with upstream-tracked files on rebase.
**B. Re-enable and edit upstream `build.yml`** — deletes/replaces `create-release`, lint, unit, e2e,
snap and Windows jobs. Every upstream edit to that 700-line file becomes a fork rebase conflict.
**C. Re-enable upstream `manual-build.yml`** — it uploads workflow artifacts only, never a Release, and
its macOS job bakes in the same signing/notarization assumptions. Would need the same edits as B for
less utility.

**Chosen: A**, with one minimal patch to the fork's own `build-android.yml` so release creation is
idempotent on both sides.

Linux scope offered as AppImage+deb+rpm, AppImage+deb, or all four including `.snap`.
**Chosen: AppImage + deb** — the two formats Linux desktop users actually install; `.rpm` and `.snap`
are sideload awkwardness or extra toolchain for no user.

## Design

### Trigger and release ownership

`on: push: tags: [v*]` + `workflow_dispatch`. `permissions: contents: write`, `concurrency` keyed by
ref with `cancel-in-progress: false` (a killed packaging run is wasted work, and tags must never
supersede each other).

A first, cheap `create-release` job (`ubuntu-latest`, seconds) creates the release **idempotently**
(`gh release view || gh release create`). `build-android.yml`'s existing release step gets the same
guard, so whichever workflow arrives first wins and the other attaches. Desktop jobs `needs:` the
create job.

### macOS job (`macos-15`)

`setup-electron-build` → `npm install @nx/nx-darwin-arm64 dmg-license && npm i` (the optional-deps bug
upstream documents) → `npm run env` → `npm run build` → package both arches with
`johannesjo/action-electron-builder` in non-release mode, `args` carrying:
`--publish never -c.mac.notarize=false -c.mac.identity=- -c.dmg.sign=false`, and
`CSC_IDENTITY_AUTO_DISCOVERY=false` in the environment.

Verify exactly two DMGs exist (`*-arm64.dmg`, `*-x64.dmg`), then `gh release upload --clobber`.

The release notes state plainly that the app is ad-hoc signed and unnotarized, with the one-line
`xattr -dr com.apple.quarantine "/Applications/Super Productivity.app"` step. A gatekeeper-bypass
instruction that users can't find is the same as a broken build.

### Linux job (`ubuntu-latest`)

`setup-electron-build` → `npm i` → `npm run env` → `npm run build` → package with
`args: '--publish never --linux AppImage deb'` (narrowing the target list is what avoids the rpm/snap
toolchains) → `tools/assert-deb-desktop-exec.sh` on the produced `.deb` (cheap regression guard on the
patched desktop entry; the snap/rpm assertions are dropped with their targets) → `gh release upload
--clobber`.

### Non-tag runs

On `workflow_dispatch` without a `v*` ref there is no release: the same packaged files go up via
`actions/upload-artifact`. This is also the iteration loop for building this workflow in the first
place, since `workflow_dispatch` only registers once the file exists on the default branch.

## Builder's calls already made (correct them if wrong)

- `npm run build` on the macOS job keeps upstream's `lint` pass. It costs minutes upstream already
  pays and stops a lint-broken tag from shipping binaries.
- No unit/e2e on either job: the suite is platform-independent, gated on every PR by `ci.yml`, and on
  macOS it historically produced flake-only failures that blocked release binaries.
- Ad-hoc (`identity: "-"`) rather than no signature: unsigned arm64 does not launch at all, so "unsigned"
  is not actually the cheaper option for the user.
- `-c.dmg.sign=false`: the DMG container does not need a signature, and only the app inside is
  gatekeeper-relevant.
- Release asset names come from `artifactName: ${name}-${arch}.${ext}` unchanged, so the fork's files
  match what upstream users download.

## What is left to the builder

- Whether to poll/wait or create-if-missing in the mac job if the Android job is the slow one
  (both are idempotent, so this is a robustness detail, not an ordering contract).
- Caching specifics beyond the shared `setup-electron-build` action.
- Exact release-note wording for the gatekeeper step.
- Whether a later Windows job should be a third job in this file or a new file.

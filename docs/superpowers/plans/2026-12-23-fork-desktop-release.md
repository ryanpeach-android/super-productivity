# Fork Desktop Releases (macOS + Linux) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** On a `v*` tag, the fork builds and attaches macOS DMGs (arm64 + x64, ad-hoc signed) and Linux AppImage + `.deb` to its own GitHub Release, for $0.

**Architecture:** One new fork-only workflow, `build-desktop-fork.yml`, with a `mac` job (`macos-15`, cross-builds x64) and a `linux` job (`ubuntu-latest`). Neither uses `needs:`; instead every job ends with an idempotent "ensure release exists, then `gh release upload --clobber`" step, so job ordering never matters and `workflow_dispatch` without a tag just uploads workflow artifacts.

**Tech Stack:** GitHub Actions, electron-builder 26.18.1 via `johannesjo/action-electron-builder`, `gh` CLI.

**Spec:** `docs/superpowers/specs/2026-12-23-fork-desktop-release-design.md`

## Global Constraints

- Recurring cost must be $0. No job may require a repository secret to succeed.
- Do not modify upstream-tracked workflows, except the marked idempotency patch to the fork's own `.github/workflows/build-android.yml`.
- macOS packaging flags, exactly: `--publish never -c.mac.notarize=false -c.mac.identity=- -c.dmg.sign=false`, with `CSC_IDENTITY_AUTO_DISCOVERY: 'false'` in the step env. (`notarize: true` in `electron-builder.yaml` is fatal without Apple credentials in electron-builder ≥ 26.18.)
- Linux packaging targets, exactly: `--publish never --linux AppImage deb`. Do not build snap or rpm on the fork.
- Asset names must match upstream byte-for-byte: `superProductivity-arm64.dmg`, `superProductivity-x64.dmg`, `superProductivity-x86_64.AppImage`, `superProductivity-amd64.deb`.
- Reuse the action SHAs already pinned in this repo's workflows verbatim. Never introduce a floating tag (`@v6`, `@master`).
- No Windows job in this plan.
- Every release-touching step must be idempotent: re-running a job, or a tag whose release already exists, must succeed rather than fail or duplicate.

## Review Focus

- **Re-running a tag job when its assets already exist** → the upload must succeed by overwriting, not fail on a 422. Pinned in Task 3/4 step "ensure release + upload" (`--clobber`) and the re-run check in Task 5.
- **Release absent when a desktop job finishes** (Android job slow, or its APK build red) → the job must create the release itself rather than fail. Pinned by `ensure_release` in Task 3/4 and exercised by the dispatch run in Task 6.
- **`workflow_dispatch` on a branch with no tag** → nothing may touch a release; outputs go to workflow artifacts. Pinned by the `if: startsWith(github.ref, 'refs/tags/v')` gate in Task 3/4 and the dispatch run in Task 6.
- **electron-builder resolving to 26.18.1, where `notarize: true` fails the build** → the override flags must actually be applied. Pinned by the `codesign … Signature=adhoc` assertion in Task 4.
- **x64 DMG cross-built on an arm64 runner** → both arches must be produced, not just the native one. Pinned by the two-filename assertion in Task 4.

---

### Task 1: Idempotent release creation in the Android fork job

**Files:**
- Modify: `.github/workflows/build-android.yml` (the final "Create GitHub Release with the APK" step)

**Interfaces:**
- Produces: a `v*`-tag-triggered job that creates the release only if missing and uploads with `--clobber`, so any other tag-triggered workflow (this plan's, later) may attach assets in either order.

- [ ] **Step 1: Read the current final step**

Run: `tail -20 .github/workflows/build-android.yml`
Expected: the step is named `Create GitHub Release with the APK`, guards on `startsWith(github.ref, 'refs/tags/v')`, and runs `gh release create "${TAG}" "${apks[@]}" --repo "${REPO}" --target "${GITHUB_SHA}" --title "${TAG}" --notes "..."`.

- [ ] **Step 2: Replace its `gh release create` body with ensure-then-upload**

Keep the step name, the `set -euo pipefail`, the `shopt -s nullglob`, the empty-APK guard and the existing env keys (`GH_TOKEN`, `TAG`, `REPO`). Replace only the release invocation with:

```bash
if gh release view "${TAG}" --repo "${REPO}" > /dev/null 2>&1; then
  echo "release ${TAG} already exists; attaching the APK"
elif gh release create "${TAG}" --repo "${REPO}" --target "${GITHUB_SHA}" \
  --title "${TAG}" --notes "Fork build ${TAG}."; then
  echo "created release ${TAG}"
elif gh release view "${TAG}" --repo "${REPO}" > /dev/null 2>&1; then
  echo "release ${TAG} was created concurrently"
else
  echo "::error::could not create release ${TAG}"
  exit 1
fi
gh release upload "${TAG}" "${apks[@]}" --repo "${REPO}" --clobber
```

Also add a comment line above the block: `# Fork variant: another tag-triggered workflow (build-desktop-fork.yml) may create this release first, so create-if-missing and upload with --clobber rather than assuming we own it.`

- [ ] **Step 3: Confirm the file still parses as a workflow**

Run: `rg -n "gh release (create|upload|view)" .github/workflows/build-android.yml`
Expected: exactly three `gh release view`-family lines, `create`, `upload … --clobber`, and no remaining unconditional `gh release create "${TAG}" "${apks[@]}"`.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/build-android.yml
git commit -m "ci(fork): make the APK release step idempotent"
```

---

### Task 2: New workflow file — trigger, permissions, concurrency

**Files:**
- Create: `.github/workflows/build-desktop-fork.yml`

**Interfaces:**
- Produces: a workflow named `Build Desktop (fork)` with an `on:` block every later task's jobs attach to, plus `permissions: contents: write`.
- Note for the implementer: this task's temporary `push: branches: [personal/desktop-release]` trigger is the test harness for Tasks 3–4 and is **removed in Task 5, Step 4**. The shipped trigger set is `push: tags: [v*]` plus `workflow_dispatch`.

- [ ] **Step 1: Write the file header**

```yaml
name: Build Desktop (fork)

# Fork-only release path for the desktop app. Upstream's build.yml needs Apple
# notarization, a Windows signing service and snap store credentials, none of
# which the fork has, so it stays disabled here.
on:
  push:
    tags:
      - v*
    branches: [personal/desktop-release] # TEMPORARY dev harness; removed in Task 5
  workflow_dispatch:

permissions:
  contents: write

# Packaging is never cancelled: a half-uploaded release is worse than a slow
# one, and each tag is its own group so releases cannot supersede each other.
concurrency:
  group: build-desktop-fork-${{ github.ref }}
  cancel-in-progress: false
```

- [ ] **Step 2: Verify GitHub has not registered it yet (the red state)**

Run: `gh api repos/ryanpeach-android/super-productivity/actions/workflows --jq '[.workflows[] | select(.path == "/.github/workflows/build-desktop-fork.yml")] | length'`
Expected: `0`. (The file is not pushed yet; this is the "test fails" baseline.)

- [ ] **Step 3: Commit**

```bash
git add .github/workflows/build-desktop-fork.yml
git commit -m "ci(fork): scaffold the desktop release workflow"
```

---

### Task 3: Linux job — AppImage + deb

**Files:**
- Modify: `.github/workflows/build-desktop-fork.yml` (append a `jobs:` block)

**Interfaces:**
- Consumes: the `on:` block and `permissions` from Task 2.
- Produces: job id `linux`, producing `.tmp/app-builds/superProductivity-x86_64.AppImage` and `.tmp/app-builds/superProductivity-amd64.deb`; a job-local shell function `ensure_release` reused verbatim by Task 4.

- [ ] **Step 1: Append the job**

```yaml
jobs:
  linux:
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - name: Check out Git repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v6
        with:
          persist-credentials: false

      - name: Setup Electron build environment
        uses: ./.github/actions/setup-electron-build

      - name: Install npm Packages
        uses: nick-fields/retry@ad984534de44a9489a53aefd81eb77f87c70dc60 # v4.0.0
        with:
          timeout_minutes: 10
          max_attempts: 3
          retry_wait_seconds: 15
          shell: bash
          command: npm i

      - run: npm run env # Generate env.generated.ts

      - name: Build Frontend & Electron
        run: npm run build

      - name: Package AppImage and deb
        uses: johannesjo/action-electron-builder@9ea9e2d991c97668843d57337848e3e2b1ffab3d # v1
        with:
          build_script_name: empty
          github_token: ${{ secrets.GITHUB_TOKEN }}
          release: false
          # Narrowing the target list is what keeps the rpm and snap toolchains
          # out of the fork build. --publish never because this workflow owns
          # asset naming and uploads.
          args: '--publish never --linux AppImage deb'

      - name: Verify the Linux artifact set
        run: |
          set -euo pipefail
          appimage=$(find .tmp/app-builds -maxdepth 1 -name '*.AppImage' -print -quit)
          deb=$(find .tmp/app-builds -maxdepth 1 -name '*.deb' -print -quit)
          [ -n "$appimage" ] || { echo "::error::no AppImage produced"; exit 1; }
          [ -n "$deb" ] || { echo "::error::no .deb produced"; exit 1; }
          case "$appimage" in *superProductivity-x86_64.AppImage) ;; *) echo "::error::unexpected AppImage name: $appimage"; exit 1 ;; esac
          case "$deb" in *superProductivity-amd64.deb) ;; *) echo "::error::unexpected deb name: $deb"; exit 1 ;; esac
          # Regression guard for the patched desktop entry (#11117).
          bash tools/assert-deb-desktop-exec.sh "$deb"

      - name: Attach Linux build to the release, or keep it as an artifact
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          TAG: ${{ github.ref_name }}
          REPO: ${{ github.repository }}
          SHA: ${{ github.sha }}
        run: |
          set -euo pipefail
          files=(.tmp/app-builds/*.AppImage .tmp/app-builds/*.deb)
          if [ "${GITHUB_REF_TYPE:-}" = "tag" ]; then
            ensure_release() {
              gh release view "$TAG" --repo "$REPO" > /dev/null 2>&1 && return 0
              gh release create "$TAG" --repo "$REPO" --target "$SHA" \
                --title "$TAG" --notes "Fork build $TAG: macOS and Linux desktop builds plus the Android APK. macOS is ad-hoc signed and NOT notarized." && return 0
              # A concurrent tag workflow may have created it between the two calls.
              gh release view "$TAG" --repo "$REPO" > /dev/null 2>&1
            }
            ensure_release || { echo "::error::could not create release $TAG"; exit 1; }
            gh release upload "$TAG" "${files[@]}" --repo "$REPO" --clobber
          else
            echo "not a tag build; artifacts uploaded separately"
          fi

      - name: Upload build artifacts
        if: ${{ github.ref_type != 'tag' }}
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: linux-desktop-build
          path: |
            .tmp/app-builds/*.AppImage
            .tmp/app-builds/*.deb
          if-no-files-found: error
          retention-days: 7
          overwrite: true
```

- [ ] **Step 2: Confirm the workflow registered and the Linux job runs**

Run: `git push origin personal/desktop-release` then `gh run list --workflow=build-desktop-fork.yml --branch personal/desktop-release --limit 1`
Expected: one run, triggered by `push`.

- [ ] **Step 3: Watch it to completion**

Run: `gh run watch $(gh run list --workflow=build-desktop-fork.yml --branch personal/desktop-release --limit 1 --json databaseId --jq '.[0].databaseId')`
Expected: `linux` green. If red, read `gh run view <id> --log-failed` before adjusting anything — the assertion steps exist to fail loudly on a wrong assumption (wrong flag, wrong asset name).

- [ ] **Step 4: Confirm the artifact set**

Run: `gh api repos/ryanpeach-android/super-productivity/actions/runs/$(gh run list --workflow=build-desktop-fork.yml --branch personal/desktop-release --limit 1 --json databaseId --jq '.[0].databaseId')/artifacts --jq '.artifacts[].name'`
Expected: `linux-desktop-build`.

- [ ] **Step 5: Commit**

```bash
git add .github/workflows/build-desktop-fork.yml
git commit -m "ci(fork): build AppImage and deb for release"
```

---

### Task 4: macOS job — arm64 + x64 DMGs, ad-hoc signed

**Files:**
- Modify: `.github/workflows/build-desktop-fork.yml` (add job `mac` after `linux`)

**Interfaces:**
- Consumes: the same `ensure_release` shell shape from Task 3 (each job carries its own copy; jobs do not share steps).
- Produces: `.tmp/app-builds/superProductivity-arm64.dmg` and `.tmp/app-builds/superProductivity-x64.dmg`, each containing an ad-hoc-signed app.

- [ ] **Step 1: Append the job**

```yaml
  mac:
    runs-on: macos-15
    timeout-minutes: 60
    steps:
      - name: Check out Git repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v6
        with:
          persist-credentials: false

      - name: Setup Electron build environment
        uses: ./.github/actions/setup-electron-build

      # @nx/nx-darwin-arm64 + dmg-license are skipped by npm's optional-dep bug,
      # so install them explicitly (upstream does the same).
      - name: Install npm Packages
        uses: nick-fields/retry@ad984534de44a9489a53aefd81eb77f87c70dc60 # v4.0.0
        with:
          timeout_minutes: 10
          max_attempts: 3
          retry_wait_seconds: 15
          shell: bash
          command: npm install @nx/nx-darwin-arm64 dmg-license && npm i

      - run: npm run env # Generate env.generated.ts

      - name: Build Frontend & Electron
        run: npm run build

      - name: Package DMGs
        uses: johannesjo/action-electron-builder@9ea9e2d991c97668843d57337848e3e2b1ffab3d # v1
        with:
          build_script_name: empty
          github_token: ${{ secrets.GITHUB_TOKEN }}
          release: false
          # electron-builder.yaml sets mac.notarize: true, which is a hard
          # failure without Apple credentials in >= 26.18. Override it, and sign
          # ad-hoc: an unsigned arm64 app is refused by macOS outright, while an
          # ad-hoc one launches once the user clears quarantine.
          args: '--publish never -c.mac.notarize=false -c.mac.identity=- -c.dmg.sign=false'
        env:
          CSC_IDENTITY_AUTO_DISCOVERY: 'false'

      - name: Verify DMGs and their ad-hoc signature
        run: |
          set -euo pipefail
          for arch in arm64 x64; do
            f=".tmp/app-builds/superProductivity-${arch}.dmg"
            [ -f "$f" ] || { echo "::error::missing $f"; ls -1 .tmp/app-builds; exit 1; }
          done
          mapfile -t apps < <(find .tmp/app-builds -maxdepth 3 -type d -name '*.app')
          [ ${#apps[@]} -gt 0 ] || { echo "::error::no .app found to verify signing"; exit 1; }
          for app in "${apps[@]}"; do
            if ! codesign -dv "$app" 2>&1 | grep -q 'Signature=adhoc'; then
              echo "::error::$app is not ad-hoc signed; the notarize/signing override did not apply"
              codesign -dv "$app" 2>&1 || true
              exit 1
            fi
          done

      - name: Attach macOS build to the release, or keep it as an artifact
        env:
          GH_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          TAG: ${{ github.ref_name }}
          REPO: ${{ github.repository }}
          SHA: ${{ github.sha }}
        run: |
          set -euo pipefail
          files=(.tmp/app-builds/*.dmg)
          if [ "${GITHUB_REF_TYPE:-}" = "tag" ]; then
            ensure_release() {
              gh release view "$TAG" --repo "$REPO" > /dev/null 2>&1 && return 0
              gh release create "$TAG" --repo "$REPO" --target "$SHA" \
                --title "$TAG" --notes "Fork build $TAG: macOS and Linux desktop builds plus the Android APK. macOS is ad-hoc signed and NOT notarized." && return 0
              gh release view "$TAG" --repo "$REPO" > /dev/null 2>&1
            }
            ensure_release || { echo "::error::could not create release $TAG"; exit 1; }
            gh release upload "$TAG" "${files[@]}" --repo "$REPO" --clobber
          else
            echo "not a tag build; artifacts uploaded separately"
          fi

      - name: Upload build artifacts
        if: ${{ github.ref_type != 'tag' }}
        uses: actions/upload-artifact@cf430e030ddbb5b0abf93d22962f4752f3646cd9 # v7.0.2
        with:
          name: mac-desktop-build
          path: .tmp/app-builds/*.dmg
          if-no-files-found: error
          retention-days: 7
          overwrite: true
```

- [ ] **Step 2: Push and watch both jobs**

Run: `git push origin personal/desktop-release` then the same `gh run watch` command from Task 3, Step 3.
Expected: `linux` and `mac` both green. The two assertions most likely to fail here are the ad-hoc `codesign` check (if the `-c.mac.identity=-` flag does not survive the action's arg passing) and the two-DMG check (if the x64 target needs an explicit `-c.mac.target` shape). Treat a red run as information, not as a reason to delete the assertion.

- [ ] **Step 3: Confirm both artifacts**

Run: `gh api repos/ryanpeach-android/super-productivity/actions/runs/<run-id>/artifacts --jq '.artifacts[].name'`
Expected: `linux-desktop-build` and `mac-desktop-build`.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/build-desktop-fork.yml
git commit -m "ci(fork): build ad-hoc signed arm64 and x64 DMGs"
```

---

### Task 5: Drop the dev trigger and open the PR

**Files:**
- Modify: `.github/workflows/build-desktop-fork.yml` (remove the temporary branch trigger)

- [ ] **Step 1: Remove the temporary trigger**

Delete the `branches: [personal/desktop-release] # TEMPORARY dev harness; removed in Task 5` line, leaving `push: tags: [v*]` and `workflow_dispatch:`.

- [ ] **Step 2: Confirm the trigger block is what ships**

Run: `sed -n '/^on:/,/^permissions:/p' .github/workflows/build-desktop-fork.yml`
Expected: `push:` with `tags: [v*]` only, and `workflow_dispatch:`.

- [ ] **Step 3: Commit and push**

```bash
git add .github/workflows/build-desktop-fork.yml
git commit -m "ci(fork): restrict desktop builds to v* tags and manual dispatch"
git push origin personal/desktop-release
```

- [ ] **Step 4: Open the PR into the fork**

```bash
gh pr create --repo ryanpeach-android/super-productivity --base fork --head personal/desktop-release \
  --title "ci(fork): build macOS and Linux desktop releases" \
  --body "Adds build-desktop-fork.yml: on v* tags the fork packages arm64+x64 DMGs (ad-hoc signed, unnotarized) and AppImage+deb, and attaches them to the fork release alongside the APK. Also makes the Android release step idempotent so both tag workflows can create/attach in either order. Design: docs/superpowers/specs/2026-12-23-fork-desktop-release-design.md"
```

- [ ] **Step 5: Merge it**

The fork's branch protection requires one review and admin override is available (`enforce_admins: off`), so merge with `gh pr merge --admin --rebase` if a self-review is not possible. Keep history linear.

---

### Task 6: Verify the shipped trigger paths on `fork`

**Files:** none.

- [ ] **Step 1: Confirm `workflow_dispatch` now registers on the default branch**

Run: `gh workflow list --repo ryanpeach-android/super-productivity | rg -i desktop`
Expected: `Build Desktop (fork)` listed as `active`.

- [ ] **Step 2: Run the dispatch path (no tag, no release)**

```bash
gh workflow run build-desktop-fork.yml --repo ryanpeach-android/super-productivity --ref fork
sleep 20; gh run list --repo ryanpeach-android/super-productivity --workflow=build-desktop-fork.yml --limit 1
```
Expected: a `workflow_dispatch` run; on success, two artifacts (`linux-desktop-build`, `mac-desktop-build`) and **no** new release in `gh release list`.

- [ ] **Step 3: Dry-run the tag path cheaply — confirm the release step is tag-gated**

Run: `gh run view <dispatch-run-id> --log | rg -c "not a tag build; artifacts uploaded separately"`
Expected: `2` (one per job) — proving neither job touched a release on a non-tag run.

- [ ] **Step 4: Hand the tag rehearsal to the user**

Do not push a `v*` tag without asking: a tag creates a real public release on the fork and cannot be quietly retracted. Present the one-line command they can run when they want the first real desktop release, and stop here:

```bash
git tag v20.4.0-desktop-test && git push origin v20.4.0-desktop-test   # then delete the tag and release afterwards
```

## Self-Review

- **Spec coverage:** macOS job + arch set (Task 4), Linux set (Task 3), ad-hoc/unnotarized + note text (Tasks 3/4 release notes, Task 4 assertion), idempotent release ownership (Tasks 1/3/4), non-tag dispatch → artifacts (Tasks 3/4 gates, Task 6), $0/no-secrets (no job references a non-`GITHUB_TOKEN` secret), no Windows (absent by design), no snap/rpm (Task 3 target narrowing).
- **Step scan:** each step is one action with a checkable result; no "TBD"/"handle edge cases" lines. The one place the implementer will need judgement is a red run in Task 4 Step 2, which the step states explicitly.
- **Type consistency:** job ids `linux`/`mac`, artifact names `linux-desktop-build`/`mac-desktop-build`, function name `ensure_release`, and asset filenames are identical wherever they appear; asset names come from the real upstream release listing, not from reading `${name}-${arch}.${ext}`.
- **Review Focus:** all five lines are pinned to assertions in Tasks 3, 4 and 6.
- **Proportion:** the plan is mostly the YAML it produces, which is unavoidable for a CI change where the YAML *is* the deliverable; there is no code to transcribe.

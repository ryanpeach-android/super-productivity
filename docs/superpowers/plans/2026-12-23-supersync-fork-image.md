# SuperSync Fork Image Publish Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Publish `ghcr.io/ryanpeach-android/supersync:vX.Y.Z` from the fork whenever a `v*` tag is pushed, without depending on upstream's repo-guarded workflow.

**Architecture:** One new fork-owned workflow file, `.github/workflows/supersync-fork-image.yml`. It resolves a tag (from the tag push, or from a `workflow_dispatch` input), checks out that tag, builds `packages/super-sync-server/Dockerfile` (default `production` target) for `linux/amd64` only, and pushes to GHCR in the fork's own namespace using the default `GITHUB_TOKEN`. Nothing existing is modified, so `upstream` syncs cannot clobber it.

**Tech Stack:** GitHub Actions (YAML), `docker/build-push-action` + `docker/metadata-action` + Buildx, GitHub Container Registry.

**Spec:** this plan's approved short design, in the session transcript of 2026-12-23 (approaches: GHCR vs workflow artifact vs release asset; chosen: GHCR). No separate spec file was written for this small change.

## Global Constraints

- Fork only. File name `.github/workflows/supersync-fork-image.yml`; no edits to `supersync-docker.yml` or any other existing workflow.
- Image: `ghcr.io/${{ github.repository_owner }}/supersync` (derived, never hardcoded) → `ghcr.io/ryanpeach-android/supersync`.
- Tags published: the `v*` tag itself, plus `latest` only for a tag that does **not** contain `-` (so `v8.0.0-rc.0` publishes only `v8.0.0-rc.0`).
- Platforms: `linux/amd64` only. No arm64 leg, no `bundle` target.
- No test gate: the tag build publishes without calling `supersync-server-tests.yml`.
- Permissions exactly `contents: read` and `packages: write`; `persist-credentials: false` on checkout.
- Every action pinned to a full commit SHA with its version as a trailing comment, reusing the pins already in this repo:

  | Action | Pin |
  | --- | --- |
  | `step-security/harden-runner` | `a0aec960f8e7f7f2a0335a089fb53d28a4bedeab` # v2.24.0 |
  | `actions/checkout` | `3d3c42e5aac5ba805825da76410c181273ba90b1` # v6 |
  | `docker/login-action` | `8aa5831fb8d48d8f76594c7ddde61ae58019f550` # v2 |
  | `docker/metadata-action` | `dc802804100637a589fabce1cb79ff13a1411302` |
  | `docker/setup-buildx-action` | `f87e5991a6d7451dcb8d9637bfbc97413f497069` # v4.4.1 |
  | `docker/build-push-action` | `c3c9e263c25d99ce0380d002d59b67737d91b0dc` # v7.4.0 |

- Accept a tag matching `^v[0-9]+\.[0-9]+\.[0-9]+(-[0-9A-Za-z.]+)?$`; fail loudly on anything else.

## Review Focus

- **A prerelease tag** (`v8.0.0-rc.0`): must publish its own tag and must **not** move `latest`. Pinned by the `latest` `enable` expression in Task 1, Step 1; not exercisable on the fork until such a tag exists (only `v20.4.0` is on `origin`).
- **Dispatching an older tag** (e.g. rebuild `v20.4.0` after a newer release): must not move `latest` backwards. The workflow pushes `latest` for whatever tag it built; this is accepted for a personal fork and is a deliberate non-goal (no "is this the newest tag?" check like upstream's `stable` retag).
- **A tag that is not `v*`** (e.g. `supersync-test`): must not trigger this workflow. Guaranteed by the `tags: ['v*']` filter, not by selection logic.
- **A workflow fix made on `fork` after an old tag was cut**: a later push of that old tag runs the *tag's* copy of the file, not `fork`'s. Nothing to build; it is a property of tag-triggered workflows and worth knowing before debugging an old tag.
- **The image's revision label**: `deploy.sh` compares `org.opencontainers.image.revision` with the checked-out tag's image-input revision. The `VCS_REF` computation must exclude this new workflow file so a fork build of a commit and an upstream build of the same commit agree.
- **First push creating the package**: GHCR packages created by `GITHUB_TOKEN` can land private, which breaks anonymous `docker pull` for a public-image promise. Checked in Task 2, Step 6, with the fix named there if it happens.

---

### Task 1: Add the workflow file

**Files:**
- Create: `.github/workflows/supersync-fork-image.yml`

**Interfaces:**
- Consumes: `packages/super-sync-server/Dockerfile`, which already accepts `--build-arg VCS_REF` and defaults to its `production` stage.
- Produces: a `workflow_dispatch` trigger named `ref` (string, required) that every later task invokes; a published image tag set used by Task 2's checks.

- [ ] **Step 1: Create `.github/workflows/supersync-fork-image.yml` with exactly this content**

```yaml
# Fork-owned SuperSync image publish. Upstream's supersync-docker.yml is guarded
# by `github.repository == 'super-productivity/super-productivity'`, so on this
# fork it can never publish. A separate file also survives `upstream` merges.
#
# A `v*` tag is cut by Build Android APK (fork), which creates the GitHub Release
# for the same tag; this workflow adds the server image for that commit.
name: SuperSync Image (fork)

on:
  push:
    tags:
      - v*
  workflow_dispatch:
    inputs:
      ref:
        description: 'Existing vX.Y.Z[-pre] tag to build and publish'
        required: true
        type: string

permissions:
  contents: read
  packages: write

# One group per tag so two tags never queue behind each other, and no
# cancel-in-progress: interrupting a run between the manifest push and the index
# push leaves a dangling layer set behind a tag that later resolves oddly.
concurrency:
  group: supersync-fork-image-${{ inputs.ref || github.ref_name }}
  cancel-in-progress: false

jobs:
  publish:
    name: Build and push to GHCR
    runs-on: ubuntu-latest
    timeout-minutes: 45
    steps:
      - name: Harden Runner
        uses: step-security/harden-runner@a0aec960f8e7f7f2a0335a089fb53d28a4bedeab # v2.24.0
        with:
          egress-policy: audit
          allowed-endpoints: >
            api.github.com:443
            github.com:443
            ghcr.io:443
            registry.npmjs.org:443
            dl-cdn.alpinelinux.org:443
            objects.githubusercontent.com:443

      # Same shape as upstream's release job: the tag must look like a version
      # before anything is built, and a prerelease is allowed but must not move
      # `latest`.
      - name: Resolve tag
        id: tag
        shell: bash
        env:
          RAW_TAG: ${{ inputs.ref || github.ref_name }}
        run: |
          set -euo pipefail
          if [[ ! "$RAW_TAG" =~ ^v[0-9]+\.[0-9]+\.[0-9]+(-[0-9A-Za-z.]+)?$ ]]; then
            echo "::error::Tag must look like vX.Y.Z or vX.Y.Z-pre, got: $RAW_TAG"
            exit 1
          fi
          echo "tag=$RAW_TAG" >> "$GITHUB_OUTPUT"
          if [[ "$RAW_TAG" == *-* ]]; then
            echo "latest=false" >> "$GITHUB_OUTPUT"
          else
            echo "latest=true" >> "$GITHUB_OUTPUT"
          fi

      - name: Check out the tag
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v6
        with:
          ref: refs/tags/${{ steps.tag.outputs.tag }}
          # Full history: `git log -1 -- <paths>` needs the commit that last
          # changed the image inputs, which may be older than the tag's tree.
          fetch-depth: 0
          persist-credentials: false

      - name: Log in to GitHub Container Registry
        uses: docker/login-action@8aa5831fb8d48d8f76594c7ddde61ae58019f550 # v2
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      # Same computation as upstream's workflow and deploy.sh, on the tag's tree.
      # This workflow file is deliberately NOT in the path list: the image does
      # not contain it, and leaving it out keeps the label equal to what an
      # upstream build of the same commit writes.
      - name: Resolve image source revision
        id: source-ref
        shell: bash
        run: |
          set -euo pipefail
          revision="$(git log -1 --format=%H -- \
            .dockerignore \
            package.json \
            package-lock.json \
            packages/shared-schema \
            packages/sync-core \
            packages/super-sync-server)"
          if [ -z "$revision" ]; then
            echo "::error::Could not resolve the SuperSync image source revision"
            exit 1
          fi
          echo "revision=$revision" >> "$GITHUB_OUTPUT"

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@f87e5991a6d7451dcb8d9637bfbc97413f497069 # v4.4.1

      # Raw tags instead of type=semver: on a dispatch the checked-out ref is the
      # default branch, so semver parsing of github.ref would yield nothing.
      - name: Extract metadata (tags)
        id: meta
        uses: docker/metadata-action@dc802804100637a589fabce1cb79ff13a1411302
        with:
          images: ghcr.io/${{ github.repository_owner }}/supersync
          tags: |
            type=raw,value=${{ steps.tag.outputs.tag }}
            type=raw,value=latest,enable=${{ steps.tag.outputs.latest }}

      - name: Build and push Docker image
        uses: docker/build-push-action@c3c9e263c25d99ce0380d002d59b67737d91b0dc # v7.4.0
        with:
          context: .
          file: ./packages/super-sync-server/Dockerfile
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
          build-args: |
            VCS_REF=${{ steps.source-ref.outputs.revision }}
          # amd64 only on purpose: the builder stage pins $BUILDPLATFORM, so an
          # arm64 leg re-runs npm ci and prisma generate under QEMU for no gain
          # unless an arm64 host needs the image.
          platforms: linux/amd64
          # No consumer of provenance attestations; it would add an untagged
          # child manifest per build.
          provenance: false
          cache-from: type=gha
          cache-to: type=gha,mode=max

      - name: Summarize
        shell: bash
        env:
          TAGS: ${{ steps.meta.outputs.tags }}
          REVISION: ${{ steps.source-ref.outputs.revision }}
        run: |
          {
            echo "### SuperSync image published"
            echo
            echo '```'
            echo "$TAGS"
            echo '```'
            echo
            echo "Revision label: \`${REVISION}\`"
            echo
            echo "Self-host against it with:"
            echo
            echo '```sh'
            echo "SUPERSYNC_IMAGE=$(echo "$TAGS" | head -1) docker compose \\"
            echo "  -f packages/super-sync-server/docker-compose.yml up -d"
            echo '```'
          } >> "$GITHUB_STEP_SUMMARY"
```

- [ ] **Step 2: Prove the file parses and the workflow is structurally valid**

Run (in the worktree): `nix run nixpkgs#actionlint -- .github/workflows/supersync-fork-image.yml`
Expected: no output, exit code 0.
If `nix` is unavailable, run `npm exec --yes --package=js-yaml -- node -e "require('js-yaml').load(require('fs').readFileSync('.github/workflows/supersync-fork-image.yml','utf8'))"` and say in the report that actionlint could not run.

- [ ] **Step 3: Prove actionlint can fail on this file (a check that cannot fail is not a check)**

Run: `sed 's|runs-on: ubuntu-latest|runs-on: ubuntu-latestz|' .github/workflows/supersync-fork-image.yml > /tmp/al-probe.yml && nix run nixpkgs#actionlint -- /tmp/al-probe.yml; echo "exit=$?"`
Expected: an error about the unknown runner label, `exit=1`. Then `rm /tmp/al-probe.yml`.

- [ ] **Step 4: Commit**

```bash
git add .github/workflows/supersync-fork-image.yml
git commit -m "ci: publish supersync image to fork GHCR on v* tags"
```

---

### Task 2: Publish for real and check the artifact

**Files:** none (verification only). Evidence from this task goes into the PR body.

**Interfaces:**
- Consumes: `ref` input from Task 1 Step 1; the `v20.4.0` tag, which is the only tag on `origin` and points at `c565a46fcb`.
- Produces: a green run URL and image digest quoted in the final report; a decision recorded if the package needs its visibility flipped.

- [ ] **Step 1: Push the branch and open the PR**

```bash
git push -u origin ci/supersync-fork-image   # push without -u if the gate rejects it
gh pr create --repo ryanpeach-android/super-productivity \
  --base fork --head ci/supersync-fork-image \
  --title "ci: publish supersync image to fork GHCR on v* tags" \
  --body "Adds a fork-owned workflow that builds packages/super-sync-server/Dockerfile (amd64, production target) on a v* tag push and pushes ghcr.io/ryanpeach-android/supersync:<tag> (+ latest for non-prerelease tags). Upstream's supersync-docker.yml stays untouched: it is repo-guarded and gets overwritten on upstream syncs."
```

Expected: PR URL printed.

- [ ] **Step 2: Merge to `fork`**

`gh pr merge --repo ryanpeach-android/super-productivity <number> --rebase`
Expected: merged. `workflow_dispatch` only lists workflows present on the default branch, so this step is what makes Step 3 possible. If branch protection refuses (a review is required and admins are exempt), report the PR URL and ask the user to merge instead of bypassing protection.

- [ ] **Step 3: Dispatch a build of the existing tag**

```bash
gh workflow run supersync-fork-image.yml \
  --repo ryanpeach-android/super-productivity \
  --ref fork -f ref=v20.4.0
```
Expected: "Created workflow_dispatch event". Then poll the run:
`gh run list --repo ryanpeach-android/super-productivity --workflow supersync-fork-image.yml --limit 1`

- [ ] **Step 4: Confirm the run went green**

`gh run view <run-id> --repo ryanpeach-android/super-productivity --log-failed` (no output means no failed steps), and `gh run view <run-id> --repo ryanpeach-android/super-productivity` shows `✓`.
Expected: success, with the job summary listing two tags (`v20.4.0` and `latest`).

- [ ] **Step 5: Confirm the revision label matches what the tag expects**

Unpack the pushed image's labels without pulling the whole image — on a machine without a running daemon, `docker manifest inspect` and `gh api` both work with just the CLI and a token:
`gh api /users/ryanpeach-android/packages/container/supersync/versions --jq '.[].metadata.container.tags'`
and compare the run's `VCS_REF` step output with `git log -1 --format=%H -- .dockerignore package.json package-lock.json packages/shared-schema packages/sync-core packages/super-sync-server` executed **on the tag**.
Expected: the two SHAs are equal. If `gh api` returns 403 on packages, record that the token lacks `read:packages` and rely on the run log's revision instead.

- [ ] **Step 6: Check anonymous pullability (package visibility)**

`docker manifest inspect ghcr.io/ryanpeach-android/supersync:v20.4.0` with no prior `docker login` for `ghcr.io`.
Expected: a manifest JSON. If it returns `unauthorized`, the package landed private: report it and tell the user to set the package's visibility to public (Package settings → Change visibility), then re-check. Anonymous access is the promise that made GHCR the choice over artifacts.

- [ ] **Step 7: Report**

State in the final message: run URL, tags pushed, the revision SHA, whether the package was already public, and the exact self-host line:

```bash
SUPERSYNC_IMAGE=ghcr.io/ryanpeach-android/supersync:v20.4.0 \
  docker compose -f packages/super-sync-server/docker-compose.yml up -d
```

Also note what remains unverified: the `push: tags` trigger itself (firing it means cutting a real `v*` tag, which also triggers the Android APK build and creates a Release), and `latest` suppression for a prerelease tag (no prerelease tag exists on `origin`).

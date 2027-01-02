# Open Source Contributions

**[Watch the contribution walkthroughs](https://developer-az.github.io/su26-ai301-contribution/)** · Pick an arena or tap **Play all** to watch all eight. Each short animation illustrates the change alongside the relevant lines of code. The [standalone page](index.html) also works offline with a dated status snapshot.

[![Preview of the eight contribution arenas with the Azure SDK selected](arenas.webp)](https://developer-az.github.io/su26-ai301-contribution/)

**Student:** Anthony Zhou  
**Repository (Contributions 1–2):** https://github.com/kevinanielsen/go-fast-cdn  
**Fork (Contributions 1–2):** https://github.com/developer-az/go-fast-cdn  
**Repository (Contribution 3):** https://github.com/testing-library/jest-dom  
**Fork (Contribution 3):** https://github.com/developer-az/jest-dom  
**Repository (Contribution 4):** https://github.com/moby/moby  
**Fork (Contribution 4):** https://github.com/developer-az/moby  
**Repository (Contribution 5):** https://github.com/gitui-org/gitui  
**Fork (Contribution 5):** https://github.com/developer-az/gitui  
**Repository (Contribution 6):** https://github.com/highcharts/highcharts  
**Fork (Contribution 6):** https://github.com/developer-az/highcharts  
**Repository (Contribution 7):** https://github.com/Azure/azure-sdk-for-go  
**Fork (Contribution 7):** https://github.com/developer-az/azure-sdk-for-go  
**Repository (Contribution 8):** https://github.com/GreptimeTeam/greptimedb  
**Fork (Contribution 8):** https://github.com/developer-az/greptimedb

| # | Issue | Status |
|---|-------|--------|
| 1 | [#232 — Update goreleaser config and release workflow](https://github.com/kevinanielsen/go-fast-cdn/issues/232) | **Complete** |
| 2 | [#232 follow-up — Replace deprecated `archives.builds` with `ids`](https://github.com/kevinanielsen/go-fast-cdn/issues/232) | **Open — owner approved, CI failed** ([#248](https://github.com/kevinanielsen/go-fast-cdn/pull/248)) |
| 3 | [#441 — Support `range` widgets in `toHaveDisplayValue`](https://github.com/testing-library/jest-dom/issues/441) | **Submitted — Awaiting Review** ([#767](https://github.com/testing-library/jest-dom/pull/767)) |
| 4 | [#48408 — Correct API status for images get APIs](https://github.com/moby/moby/issues/48408) | **Submitted — Awaiting Review** ([#54562](https://github.com/moby/moby/pull/54562)) |
| 5 | [#2556 — Support opening inside of Helix](https://github.com/gitui-org/gitui/issues/2556) | **Submitted — Awaiting Review** ([#3091](https://github.com/gitui-org/gitui/pull/3091)) |
| 6 | [#23120 — Out of order `tickPositions` on linked y-axes](https://github.com/highcharts/highcharts/issues/23120) | **Submitted — Awaiting Review** ([#25857](https://github.com/highcharts/highcharts/pull/25857)) |
| 7 | [#28333 — Unique pager IDs for concurrent fake pagers](https://github.com/Azure/azure-sdk-for-go/issues/28333) | **Submitted — Awaiting Review** ([#28336](https://github.com/Azure/azure-sdk-for-go/pull/28336)) |
| 8 | [#12056 — `json_to_string` rejects JSON2 columns](https://github.com/GreptimeTeam/greptimedb/issues/12056) | **Submitted — Awaiting Review** ([#12059](https://github.com/GreptimeTeam/greptimedb/pull/12059)) |

---

# Contribution 1: Update goreleaser config and release workflow

**Contribution Number:** 1  
**Issue:** https://github.com/kevinanielsen/go-fast-cdn/issues/232  
**Status:** Complete  
**Issue comment:** https://github.com/kevinanielsen/go-fast-cdn/issues/232#issuecomment-4645216364

---

## Why I Chose This Issue

I picked this issue because I want more hands-on experience with real CI and release pipelines, not just running builds locally. Updating the GoReleaser config and fixing a failing release workflow feels like a practical way to learn how Go projects are actually shipped in production.

It also lines up with my goal of getting better at debugging problems that only show up in CI. By working through why the release job fails while local and Docker builds pass, I'm hoping to deepen my understanding of how environment differences and configuration choices affect a project's reliability.

---

## Understanding the Issue

### Problem Description

The release workflow for this project is out of date and unreliable. The GoReleaser config uses an old version format and deprecated options, and the release job fails with Go build errors even though local and Docker builds succeed.

### Expected Behavior

The release workflow should run successfully in GitHub Actions using a current GoReleaser configuration. It should build the project without warnings or Go build errors, producing the expected release artifacts.

### Current Behavior (at time of investigation)

When the release workflow runs, GoReleaser reports that only version 2 configuration files are supported and that `archives.format` is deprecated. The workflow then fails with CGO-related Go build errors that do not appear when running the build locally or via the Dockerfile.

### Affected Components

This primarily affects the GoReleaser configuration file (`.goreleaser.yaml`) and the GitHub Actions release workflow, as well as the Go build configuration used during that workflow.

---

## Reproduction Process

### Environment Setup

1. Forked the repository at https://github.com/developer-az/go-fast-cdn
2. Cloned the fork locally: `git clone https://github.com/developer-az/go-fast-cdn`
3. Installed Go (>=1.21.3), Docker, pnpm, and Node.js 20 as required by the project
4. Confirmed local build succeeds with `make build` and Docker build succeeds with `docker-compose up -d`

### Steps to Reproduce

1. Fork or clone the upstream repo at the state before PR #234 (commit `d3398fd`)
2. Trigger the release workflow manually via GitHub Actions (`workflow_dispatch`) or push a tag
3. Observe the GoReleaser step fail with: `WARN only version: 2 configuration files are supported, yours is version: 0`
4. Observe the deprecation warning: `DEPRECATED: archives.format should not be used anymore`
5. Watch the build fail with CGO-related Go build errors that don't occur locally or in the Dockerfile

### Reproduction Evidence

- **Upstream failing run:** https://github.com/kevinanielsen/go-fast-cdn/actions/runs/22641464756/job/65618351522
- **My fork (used for investigation):** https://github.com/developer-az/go-fast-cdn
- **My findings:** The `.goreleaser.yaml` was missing `version: 2` at the top, causing GoReleaser v2 to reject it. The `archives` section used the deprecated `format` key instead of `formats`. The release workflow used `goreleaser/goreleaser-action@v6` without Docker-based cross-compilation, which lacks the CGO toolchains needed to build for Linux/macOS/Windows with CGO enabled (required for WEBP support via `github.com/chai2010/webp`).

---

## Solution Approach

### Analysis

There are two distinct root causes:

1. **Outdated GoReleaser config format:** The `.goreleaser.yaml` lacked `version: 2` at the top, causing GoReleaser v2 to reject the configuration with a version mismatch warning and fall back to broken defaults. Additionally, the `archives` entries used the deprecated `format` key (singular) which was removed in v2 in favor of `formats` (plural).

2. **Missing CGO cross-compilation toolchains in CI:** The release workflow was calling the standard `goreleaser/goreleaser-action` GitHub Action, which runs GoReleaser in the plain GitHub Actions runner environment. This environment does not have the cross-compilation toolchains (e.g., `aarch64-linux-gnu-gcc`, `arm-linux-gnueabihf-gcc`, `o64-clang`, `x86_64-w64-mingw32-gcc`) needed to build CGO-enabled binaries for multiple platforms. Local builds and Docker builds succeed because they either don't cross-compile or use a Docker image that includes these tools.

### Proposed Solution

- Add `version: 2` to the top of `.goreleaser.yaml` to satisfy GoReleaser v2's configuration format requirement
- Replace all `format:` keys with `formats:` in the `archives` section of `.goreleaser.yaml`
- Replace the `goreleaser/goreleaser-action` step in the release workflow with a `docker run` call using the `goreleaser/goreleaser-cross:v1.27.0` image, which bundles all required CGO cross-compilation toolchains
- Fix the tag push step in the workflow to include git user config and `git push origin <tag>` so manual dispatch tagging works correctly

### Implementation Plan

Using UMPIRE framework (adapted):

**Understand:** The release workflow fails because (a) GoReleaser v2 rejects the old `version: 0` config format and the deprecated `format` key in archives, and (b) the GitHub Actions runner lacks CGO cross-compilation toolchains needed to produce multi-platform binaries with WEBP support.

**Match:** The project already uses `goreleaser-cross` referenced in its `Makefile` and `README.md` for local releases. The fix aligns CI with how releases are meant to be run locally. The `goreleaser/goreleaser-cross` Docker image is the canonical solution for CGO cross-compilation in GoReleaser workflows.

**Plan:**
1. In `.goreleaser.yaml`: Add `version: 2` as the first line
2. In `.goreleaser.yaml`: Change every `format: zip` under `archives` to `formats: zip` (7 occurrences)
3. In `.github/workflows/release.yml`: Remove the `goreleaser/goreleaser-action@v6` step
4. In `.github/workflows/release.yml`: Add a `docker/setup-buildx-action@v3` step
5. In `.github/workflows/release.yml`: Add a `docker run` step using `goreleaser/goreleaser-cross:v1.27.0` that mounts the workspace and passes `GITHUB_TOKEN`
6. In `.github/workflows/release.yml`: Fix the tag creation step to add git user config and push the tag to origin

**Implement:** https://github.com/developer-az/go-fast-cdn/tree/main

**Review:**
- Follows project's `CONTRIBUTING.md` guidelines
- No new dependencies introduced
- Workflow changes are minimal and targeted
- Config changes match GoReleaser v2 documentation

**Evaluate:** Verify by triggering the release workflow and confirming GoReleaser completes without version warnings, CGO build errors, or failed artifact generation.

---

## Testing Strategy

### Unit Tests

- [x] Test case 1: Run `goreleaser release --snapshot --clean` via `goreleaser-cross` Docker image — **passed**, snapshot artifacts produced for all 6 platforms
- [x] Test case 2: Run `pnpm --dir=./ui build` + `go test ./...` to confirm the project still builds and tests — **passed** on Linux CI; local Windows run blocked by disk space during CGO compile
- [x] Test case 3: Run `goreleaser check` — **partial**: original `version: 0` and `archives.format` issues resolved on `main`; one remaining deprecation (`archives.builds`) identified for Contribution 2

### Integration Tests

- [x] Confirm upstream release workflow succeeds on `main` — recorded as passed during investigation. Historical run `22668518856` is no longer available.
- [x] Confirm all expected release artifacts (binaries + archives for all 6 platforms) — **confirmed**: linux-amd64, linux-arm64, linux-armv7, darwin-amd64, darwin-arm64, windows-amd64

### Manual Testing

Ran `goreleaser release --snapshot --clean` locally using the `goreleaser/goreleaser-cross:v1.27.0` Docker image against upstream `main`. GoReleaser completed without the original version or `archives.format` deprecation warnings and produced snapshot artifacts for all configured platforms.

---

## Implementation Notes

### Progress Summary

Investigated the failing CI run and independently identified both root causes: the missing `version: 2` declaration and the lack of CGO cross-compilation toolchains in the standard goreleaser GitHub Action. Validated the fix on upstream `main` after PR #234 and PR #237 merged. Confirmed the fork is in sync with upstream.

### Outcome

The primary issues described in #232 were fixed upstream before I opened a separate PR:

| Change | Upstream PR | Status on `main` |
|--------|-------------|------------------|
| `version: 2` + goreleaser-cross in CI | [#234](https://github.com/kevinanielsen/go-fast-cdn/pull/234) | Merged |
| `format` → `formats` in archives | [#237](https://github.com/kevinanielsen/go-fast-cdn/pull/237) | Merged |
| Release workflow green on `main` | [run 22668518856](https://github.com/kevinanielsen/go-fast-cdn/actions/runs/22668518856) | Verified |

My analysis matched the maintainer's solution. I commented on the issue to claim it and documented reproduction steps, root-cause analysis, and local validation. One remaining GoReleaser deprecation (`archives.builds` → `archives.ids`) is tracked as Contribution 2.

### Key Upstream Commits Referenced

- [`20a5bcb`](https://github.com/kevinanielsen/go-fast-cdn/commit/20a5bcb) — CI: Fix release workflow (goreleaser-cross Docker image, tag push fix)
- [`9b7b9fb`](https://github.com/kevinanielsen/go-fast-cdn/commit/9b7b9fb) — Change `format` to `formats` in goreleaser config

---

## Pull Request

**PR Link:** N/A — equivalent fix merged upstream via [#234](https://github.com/kevinanielsen/go-fast-cdn/pull/234) and [#237](https://github.com/kevinanielsen/go-fast-cdn/pull/237) before a separate PR was submitted under my account.

**Maintainer Feedback:** No direct reply to my issue comment yet. Release workflow success on `main` confirms the fix is in production.

**Status:** Complete (investigation, validation, and issue claim documented; upstream fix verified)

---

## Learnings & Reflections

### Technical Skills Gained

- How GoReleaser v2 config versioning works and why deprecated fields break CI silently
- Why CGO cross-compilation requires platform-specific toolchains that plain GitHub Actions runners lack
- How to use `goreleaser-cross` Docker for reproducible multi-platform releases
- How to compare local, Docker, and CI build environments to isolate environment-specific failures

### Challenges Overcome

- Discovering that upstream had already merged the fix while I was still documenting my approach — learned to check open PRs and `main` branch state early
- Validating releases on Windows required Docker path mounting and dealing with local disk constraints during CGO builds

### What I'd Do Differently Next Time

- Comment on the issue and open a draft PR earlier, before spending time re-implementing a fix that may already be in flight
- Run `goreleaser check` first — it surfaces deprecations like `archives.builds` that snapshot releases still tolerate

---

## Resources Used

- [GoReleaser v2 migration guide](https://goreleaser.com/deprecations/)
- [goreleaser-cross Docker image docs](https://github.com/goreleaser/goreleaser-cross)
- [GitHub Actions - actions/checkout](https://github.com/actions/checkout)
- [kevinanielsen/go-fast-cdn issue #232](https://github.com/kevinanielsen/go-fast-cdn/issues/232)
- [Upstream fix PR #234](https://github.com/kevinanielsen/go-fast-cdn/pull/234)
- [Upstream fix PR #237](https://github.com/kevinanielsen/go-fast-cdn/pull/237)

---
---

# Contribution 2: Replace deprecated `archives.builds` in GoReleaser config

**Contribution Number:** 2  
**Issue:** https://github.com/kevinanielsen/go-fast-cdn/issues/232 (follow-up)  
**Status:** Open — owner approved, CI failed

**Planned branch:** `fix/goreleaser-archives-ids` (pushed)

---

## Why I'm Continuing on #232

Contribution 1 resolved the original release workflow failures (`version: 0`, `archives.format`, CGO build errors). After validating upstream `main`, `goreleaser check` still reports:

```
DEPRECATED: archives.builds should not be used anymore
configuration is valid, but uses deprecated properties
```

GoReleaser v2.8+ renamed `archives.builds` to `archives.ids`. Snapshot releases work, but `goreleaser check` fails until this is updated. This is a small, non-duplicate follow-up where I can submit my own PR.

---

## Understanding the Issue

### Problem Description

Each archive entry in `.goreleaser.yaml` uses the deprecated `builds:` key to reference which build target to package. GoReleaser now expects `ids:` instead.

### Expected Behavior

`goreleaser check` passes with no deprecation warnings or errors.

### Current Behavior

`goreleaser check` exits with an error citing deprecated `archives.builds`. Snapshot releases still succeed.

### Affected Components

- `.goreleaser.yaml` — 6 archive entries under `archives:` (lines ~110–163)

---

## Proposed Solution

Rename `builds:` to `ids:` inside each `archives:` block (do **not** change the top-level `builds:` section that defines compile targets):

```yaml
# Before
archives:
  - id: linux-amd64
    builds:
      - linux-amd64

# After
archives:
  - id: linux-amd64
    ids:
      - linux-amd64
```

Reference: [GoReleaser deprecations — archives.builds](https://goreleaser.com/deprecations/#archivesbuilds)

---

## Implementation Plan

1. ~~Comment on [#232](https://github.com/kevinanielsen/go-fast-cdn/issues/232) with a progress update and intent to open a follow-up PR~~
2. ~~Create branch `fix/goreleaser-archives-ids` from upstream `main`~~
3. ~~Replace `builds:` with `ids:` in all 6 archive entries in `.goreleaser.yaml`~~
4. Run `goreleaser check` via `goreleaser/goreleaser-cross:v1.27.0` Docker image
5. Run `goreleaser release --snapshot --clean` to confirm all 6 platform artifacts still build
6. ~~Open draft PR to upstream with `Fixes #232` in the description~~

### Code Changes

- **File modified:** `.goreleaser.yaml`
- **Change:** Renamed `builds:` → `ids:` in all 6 archive entries (6 insertions, 6 deletions)
- **Branch:** https://github.com/developer-az/go-fast-cdn/tree/fix/goreleaser-archives-ids
- **Commit:** `c5a1336` — fix: replace deprecated archives.builds with ids in goreleaser config

---

## Testing Strategy

- [ ] `goreleaser check` — passes with no deprecation warnings
- [ ] `goreleaser release --snapshot --clean` — all 6 platform zips produced
- [ ] `go test ./...` — existing tests still pass

---

## Pull Request

**PR Link:** https://github.com/kevinanielsen/go-fast-cdn/pull/248

**Status:** Open. The [repository owner approved the patch](https://github.com/kevinanielsen/go-fast-cdn/pull/248#pullrequestreview-4645125760). The [Go test job](https://github.com/kevinanielsen/go-fast-cdn/actions/runs/28845506466/job/85548373172) failed; the cause remains unverified.

**Suggested follow-up comment on [#232](https://github.com/kevinanielsen/go-fast-cdn/issues/232):**

> Update: The original release workflow issues are fixed on `main` (#234/#237). I opened PR #248 to address the remaining GoReleaser deprecation (`archives.builds` → `archives.ids`) so `goreleaser check` passes cleanly.

---

## Resources Used

- [GoReleaser deprecations — archives.builds](https://goreleaser.com/deprecations/#archivesbuilds)
- [kevinanielsen/go-fast-cdn issue #232](https://github.com/kevinanielsen/go-fast-cdn/issues/232)

---
---

# Contribution 3: Support `range` widgets in `toHaveDisplayValue`

**Contribution Number:** 3  
**Issue:** https://github.com/testing-library/jest-dom/issues/441  
**Status:** Submitted — Awaiting Review  
**Pull Request:** https://github.com/testing-library/jest-dom/pull/767  
**Tracking issues:** [Research #4](https://github.com/developer-az/su26-ai301-contribution/issues/4) · [Work #5](https://github.com/developer-az/su26-ai301-contribution/issues/5) · [Testing #6](https://github.com/developer-az/su26-ai301-contribution/issues/6) · [Review #7](https://github.com/developer-az/su26-ai301-contribution/issues/7)

---

## Why I Chose This Issue

I wanted to contribute to a widely used testing library where the change would be small, focused, and easy to validate with a real test suite. `testing-library/jest-dom` is used across many JavaScript projects, and this issue was labeled `good first issue` with no assignee or open pull request.

The bug also had a clear accessibility angle: range inputs can expose `aria-valuetext` / `aria-valuenow` to describe the value users actually see, but `.toHaveDisplayValue()` was ignoring those attributes and only comparing the raw `value`.

---

## Understanding the Issue

### Problem Description

For `<input type="range">` elements, `.toHaveDisplayValue()` always read `htmlElement.value`. When the element provides `aria-valuetext` (for example `"50%"`) or `aria-valuenow`, the matcher still compared against the raw numeric value (`"50"`), so tests could not assert the user-visible value.

### Expected Behavior

For `<input type="range">`, `.toHaveDisplayValue()` should use:
1. `aria-valuetext` when present
2. otherwise `aria-valuenow` when present
3. otherwise the input's `value`

Per the maintainer discussion on the issue, the change stays scoped to `<input type="range">`; non-form ARIA widgets such as `role="slider"` and `role="progressbar"` are not extended.

### Current Behavior

`<input type="range" value="50" aria-valuetext="50%">` matched `'50'` and failed for `'50%'`:

```text
Expected element to have display value:
  50%
Received:
  ["50"]
```

### Affected Components

- `src/to-have-display-value.js` — range input value resolution
- `src/__tests__/to-have-display-value.js` — regression tests
- `README.md` — matcher documentation

---

## Reproduction Process

### Environment Setup

1. Forked https://github.com/testing-library/jest-dom to https://github.com/developer-az/jest-dom
2. Cloned the repository locally and installed dependencies with `npm install`
3. Confirmed Node.js >= 22 and npm are available

### Steps to Reproduce

1. Render `<input type="range" min="0" max="100" value="50" aria-valuetext="50%" />`
2. Call `expect(element).toHaveDisplayValue('50%')`
3. Observe the matcher receives `["50"]` instead of `"50%"`

### Reproduction Evidence

A temporary Jest test reproduced the failure before the fix:

```text
Expected element to have display value:
  50%
Received:
  ["50"]
```

---

## Solution Approach

### Analysis

`getValues()` in `src/to-have-display-value.js` returned `[htmlElement.value]` for every input type except `select`. Range inputs have accessible value text attributes that represent the displayed value, so they need a small range-specific resolution path.

### Proposed Solution

- Add a range-input branch in `getValues()`
- Resolve the value via `aria-valuetext` → `aria-valuenow` → `value`
- Add focused tests covering plain values, ARIA attributes, precedence, updates, and fallback
- Document the behavior in `README.md`

### Implementation Plan

1. Update `src/to-have-display-value.js`
2. Add regression tests in `src/__tests__/to-have-display-value.js`
3. Update `README.md`
4. Run the full validation script
5. Open a PR linking issue #441

### Code Changes

- **Files modified:** `src/to-have-display-value.js`, `src/__tests__/to-have-display-value.js`, `README.md`
- **Diff:** 58 insertions, 5 deletions
- **Branch:** https://github.com/developer-az/jest-dom/tree/feat/display-value-range-aria-valuetext
- **Commit:** `bc0046d` — feat: support range input aria-valuetext in toHaveDisplayValue

---

## Testing Strategy

### Unit Tests

- [x] Targeted tests: `npx jest src/__tests__/to-have-display-value.js --runInBand --coverage=false` — passed (2 projects, 18 tests)
- [x] New tests cover plain range value, `aria-valuetext`, `aria-valuenow` fallback, precedence, attribute updates, numeric comparison, and existing checkbox/radio rejection
- [x] Full suite: `CI=true FORCE_COLOR=true npm run validate` — passed (64 suites, 634 tests, 118 snapshots, 100% coverage)
- [x] Type tests: `npm run test:types` — passed

### Lint and Build

- [x] `npm run lint -- --no-cache` — passed
- [x] `npm run build` — passed (run as part of `validate`)

### Manual Testing

Verified baseline failure before the fix, then confirmed `aria-valuetext` and `aria-valuenow` behavior through the Jest tests above.

---

## Implementation Notes

### Progress Summary

Investigated the issue, confirmed maintainer scope in the discussion, reproduced the failure locally, implemented range input value resolution, added tests and documentation, and ran the repository's full validation pipeline.

### Spawned Tracking Issues

Created four issues in the contribution tracker for this contribution:

- Research: https://github.com/developer-az/su26-ai301-contribution/issues/4
- Work: https://github.com/developer-az/su26-ai301-contribution/issues/5
- Testing: https://github.com/developer-az/su26-ai301-contribution/issues/6
- Review: https://github.com/developer-az/su26-ai301-contribution/issues/7

All four were completed and closed with the implementation, test, and PR links.

---

## Pull Request

**PR Link:** https://github.com/testing-library/jest-dom/pull/767

**Status:** Open — awaiting maintainer review

**Checklist:**

- [x] Documentation updated
- [x] Tests added
- [x] Matcher signature/type definitions unchanged
- [x] Full validation passes

---

## Learnings & Reflections

### Technical Skills Gained

- Learned how jest-dom resolves displayed values and how form inputs expose accessible value attributes
- Practiced keeping a contribution tightly scoped to the maintainer's requested behavior
- Ran the project's full CI validation flow locally (`validate`, coverage thresholds, type tests, lint)

### Challenges Overcome

- Distinguished the issue's original broad `range` wording from the maintainer's clarification limiting scope to `<input type="range">`
- Confirmed `aria-valuetext` / `aria-valuenow` precedence with tests rather than assuming jsdom attribute behavior
- Discovered that full Jest snapshots depend on `FORCE_COLOR=true` when run locally

### What I'd Do Differently Next Time

- Reproduce the issue before commenting on it so the claim comment includes concrete evidence
- Check the repository's exact validation command (`npm run validate`) and its environment variables earlier

---

## Resources Used

- [testing-library/jest-dom issue #441](https://github.com/testing-library/jest-dom/issues/441)
- [testing-library/jest-dom pull request #767](https://github.com/testing-library/jest-dom/pull/767)
- [WAI-ARIA `aria-valuetext`](https://www.w3.org/TR/wai-aria-1.1/#aria-valuetext)
- [WAI-ARIA `aria-valuenow`](https://www.w3.org/TR/wai-aria-1.1/#aria-valuenow)

---
---

# Contribution 4: Correct API status for images get APIs

**Contribution Number:** 4  
**Issue:** https://github.com/moby/moby/issues/48408  
**Status:** Submitted — Awaiting Review  
**Pull Request:** https://github.com/moby/moby/pull/54562  
**Tracking issues:** [Research #9](https://github.com/developer-az/su26-ai301-contribution/issues/9) · [Work #10](https://github.com/developer-az/su26-ai301-contribution/issues/10) · [Testing #11](https://github.com/developer-az/su26-ai301-contribution/issues/11) · [Review #12](https://github.com/developer-az/su26-ai301-contribution/issues/12)

---

## Why I Chose This Issue

Moby is a widely used container engine, and this was a concrete API correctness bug: invalid image references returned HTTP 500 instead of HTTP 400. The repository has a clear AI-assistance policy that allows disclosed AI help, and the issue was open, unassigned, and had no active pull request.

Working on it also gave me experience with Moby's layered daemon code, error classification with `errdefs`, and focused Go package/integration tests.

---

## Understanding the Issue

### Problem Description

`GET /images/get?names=A` and `GET /images/A/get` with invalid image references returned HTTP 500 with an invalid-reference error instead of HTTP 400. Valid references to missing images should continue returning HTTP 404.

### Expected Behavior

- Invalid image reference format → HTTP 400 (`errdefs.InvalidParameter`)
- Valid but missing image → HTTP 404 (`errdefs.NotFound`)

### Current Behavior

On current `master`, the primary issue repro was already handled in `resolveImage`/`parseNames`, but remaining untyped reference-parse error paths in the containerd exporter and graphdriver `tarexport` still returned generic errors. Exporting a full 64-character hex image ID could also fail `ParseNormalizedNamed` after resolving as a digest, so that path needed care.

### Affected Components

- `daemon/containerd/image_exporter.go`
- `daemon/internal/image/tarexport/save.go`
- Unit/integration regression tests for image save/export

---

## Reproduction Process

### Steps to Reproduce

1. Call `GET /images/get?names=A` or `GET /images/A/get` against a Moby daemon.
2. Observe HTTP 500 for invalid reference format instead of 400.
3. Call with a valid missing image and confirm 404 must be preserved.

### Reproduction Evidence

Issue report: https://github.com/moby/moby/issues/48408

Local validation focused on the affected Go package tests and Linux compile checks because a full Docker daemon was not available locally.

---

## Solution Approach

### Proposed Solution

- Wrap remaining `ParseNormalizedNamed` failures with `errdefs.InvalidParameter` in `daemon/containerd/image_exporter.go`, unless the reference was resolved as a specific digest (covers full 64-character hex IDs).
- Wrap the remaining invalid-reference fallback in `daemon/internal/image/tarexport/save.go` with `errdefs.InvalidParameter`.
- Add unit tests for invalid references, missing images, full-ID export, and an API integration regression test for 400/404.

### Code Changes

- **Files modified:** `daemon/containerd/image_exporter.go`, `daemon/containerd/image_save_test.go`, `daemon/internal/image/tarexport/save.go`, `daemon/internal/image/tarexport/save_test.go`, `integration/image/save_test.go`
- **Branch:** `fix/image-get-invalid-ref-400`
- **Commit:** `eaa07a7bc4a50ef55d843e40d2ef9b3dadecdc0d`

---

## Testing Strategy

- [x] `go test ./daemon/internal/image/... -count=1` — passed
- [x] `go test ./daemon/containerd -run 'TestImageSave|TestImageMultiplatformSave' -count=1` — passed
- [x] `GOOS=linux CGO_ENABLED=0 go test -c ./daemon/containerd` — passed
- [x] `GOOS=linux CGO_ENABLED=0 go test -c ./integration/image` — passed
- [x] `GOOS=linux CGO_ENABLED=0 go vet ./daemon/containerd ./daemon/internal/image/tarexport ./integration/image` — passed
- [ ] Full Linux integration run with a live daemon — pending upstream CI

---

## Implementation Notes

AI usage is disclosed in the PR description per Moby's policy, with `Created with: OpenCode` at the end. The diff is minimal and includes a changelog release note.

### Outcome

Opened PR #54562. Initial repository checks (`labeler`, `ai-assisted`, `DCO`) passed; maintainer review and Linux CI remain.

---

## Learnings & Reflections

- Learned how `errdefs.InvalidParameter` maps daemon error types to HTTP status codes.
- Practiced preserving behavior for valid-but-missing images and full-hex image IDs while tightening error classification.
- Learned to verify whether a reported bug's primary repro is already fixed on `master` and focus the patch on remaining gaps.

---

## Resources Used

- [moby/moby issue #48408](https://github.com/moby/moby/issues/48408)
- [moby/moby pull request #54562](https://github.com/moby/moby/pull/54562)
- [Moby AI contribution policy](https://github.com/moby/moby/blob/master/CONTRIBUTING.md)

---
---

# Contribution 5: Support opening gitui inside Helix

**Contribution Number:** 5  
**Issue:** https://github.com/gitui-org/gitui/issues/2556  
**Status:** Submitted — Awaiting Review  
**Pull Request:** https://github.com/gitui-org/gitui/pull/3091  
**Tracking issues:** [Research #9](https://github.com/developer-az/su26-ai301-contribution/issues/9) · [Work #10](https://github.com/developer-az/su26-ai301-contribution/issues/10) · [Testing #11](https://github.com/developer-az/su26-ai301-contribution/issues/11) · [Review #12](https://github.com/developer-az/su26-ai301-contribution/issues/12)

---

## Why I Chose This Issue

This was an interesting Rust terminal-I/O problem in a popular TUI Git client, with a maintainer explicitly saying they were open to a PR. The repository has no AI-contribution restriction, the issue was unassigned with no open PR, and solving it required careful cross-platform handling.

---

## Understanding the Issue

### Problem Description

Helix's `:insert-output` captures a command's stdout and connects stdin to `/dev/null`. Because gitui tries to render on stdout, it cannot take over the terminal and appears frozen. The requested behavior is to render on `/dev/tty` when stdout is not a terminal.

### Expected Behavior

- On Unix, detect non-TTY stdout and use `/dev/tty` for TUI output/input.
- Support `--tty` to force `/dev/tty`; return a clear error if `/dev/tty` cannot be opened.
- Preserve normal terminal behavior and Windows behavior.

### Affected Components

- Terminal output/input selection and ratatui backend
- CLI arguments/help and external editor screen switching
- Dependency features for device TTY input

---

## Reproduction Process

Manual PTY checks simulated Helix-like conditions:

1. Run gitui with stdin `/dev/null`, captured stdout, and a controlling tty.
2. Before the fix, gitui could not render on `/dev/tty`.
3. After the fix, the TUI rendered on `/dev/tty`, `q` exited cleanly with empty captured stdout.
4. Without a controlling tty, gitui returned `failed to open /dev/tty: ...` with exit code 1.
5. Normal terminal mode still rendered and exited normally.

---

## Solution Approach

### Proposed Solution

- Add `src/terminal_io.rs` with a shared terminal writer (`TerminalWriter`/`SharedTerminalWriter`) and unit tests for target selection, clear open errors, and `/dev/tty` writing.
- On Unix, open `/dev/tty` when stdout is not a terminal or `--tty` is passed; keep Windows behavior unchanged and return an unsupported error for `--tty` on non-Unix.
- Enable crossterm's `use-dev-tty` feature so input events come from `/dev/tty` when stdin is unavailable.
- Route ratatui output, setup/shutdown escape sequences, and external editor screen switching/child stdio through the selected terminal.
- Log screen reset errors instead of panicking; document `--tty` in help and add a changelog entry.

### Code Changes

- **Files modified:** `src/terminal_io.rs` (new), `src/args.rs`, `src/main.rs`, `src/popups/externaleditor.rs`, `src/gitui.rs`, `Cargo.toml`, `Cargo.lock`, `CHANGELOG.md`
- **Branch:** `feat/helix-tty-support`
- **Commit:** `e03a3fc` — `feat: support rendering on /dev/tty for Helix embedding`

---

## Testing Strategy

- [x] `cargo test -p gitui` — 82 passed
- [x] `cargo test -p gitui terminal_io` — 3 passed
- [x] `cargo test -p gitui verify_app` — 1 passed
- [x] Manual PTY checks for Helix-like stdin/stdout, no controlling tty error, and normal tty mode
- [x] `cargo fmt --check` on modified files
- [ ] Windows cross-compile — not run locally (missing Windows C headers)
- [ ] External editor child TTY redirection end-to-end — not exercised

Local workspace tests also showed unrelated environment failures requiring `gpg`/`gpgsm`/`python`; modified files were clean under capped clippy lints, while full clippy hit pre-existing lints in untouched files.

---

## Implementation Notes

The PR is open as https://github.com/gitui-org/gitui/pull/3091. CI shows `action_required` for first-time contributor workflow approval. One noted potential follow-up is that OSC52 clipboard fallback still writes to stdout in `/dev/tty` mode.

---

## Learnings & Reflections

- Learned how crossterm/ratatui and external child processes interact with `/dev/tty` when stdout/stdin are redirected.
- Practiced designing a testable terminal abstraction while keeping normal and Windows paths untouched.
- Learned to distinguish local environment failures from regressions in the modified code.

---

## Resources Used

- [gitui-org/gitui issue #2556](https://github.com/gitui-org/gitui/issues/2556)
- [gitui-org/gitui pull request #3091](https://github.com/gitui-org/gitui/pull/3091)
- [gitui-org/gitui pull request #2925 (prior closed attempt)](https://github.com/gitui-org/gitui/pull/2925)

---
---

# Contribution 6: Sort unsorted `tickPositions` in Highcharts

**Contribution Number:** 6  
**Issue:** https://github.com/highcharts/highcharts/issues/23120  
**Status:** Submitted — Awaiting Review  
**Pull Request:** https://github.com/highcharts/highcharts/pull/25857  
**Tracking issues:** [Research #9](https://github.com/developer-az/su26-ai301-contribution/issues/9) · [Work #10](https://github.com/developer-az/su26-ai301-contribution/issues/10) · [Testing #11](https://github.com/developer-az/su26-ai301-contribution/issues/11) · [Review #12](https://github.com/developer-az/su26-ai301-contribution/issues/12)

---

## Why I Chose This Issue

Highcharts is a well-known charting library, and this was a clear regression with explicit maintainer guidance: `tickPositions` should work in any order by sorting internally. The issue was unassigned with no open PR, and Highcharts explicitly allows AI-assisted contributions with a required disclosure line.

---

## Understanding the Issue

### Problem Description

Starting in Highcharts Core 12.2.0, linked non-categorical y-axes trim ticks using the first and last entries of `tickPositions`, assuming the option is sorted. Passing an out-of-order array hides tick labels outside the assumed range; if the largest value is first, no labels render.

### Expected Behavior

`tickPositions` may be supplied in any numeric order; labels render sorted numerically. The supplied input option array should not be mutated.

### Affected Components

- `ts/Core/Axis/Axis.ts` (`setTickPositions`)
- New Playwright regression spec in `tests/highcharts/axis/`

---

## Reproduction Process

### Steps to Reproduce

1. Configure a linked non-categorical y-axis with `tickPositions: [0, 50, 100, 25, 75]`.
2. Observe only labels in the `0..75` range render; with `[100, 0, 25, 75, 50]`, no labels render.

### Reproduction Evidence

The new Playwright regression test failed on base commit `ccee2b28` with unsorted tick positions (`[0, 50, 100, 25, 75]` instead of sorted) and missing labels.

---

## Solution Approach

### Proposed Solution

In `Axis.setTickPositions`, copy the option with `.slice()` and sort numerically ascending before tick trimming/rendering:

```ts
tickPositions = tickPositionsOption.slice().sort((a, b): number => a - b);
```

Sorting happens on the existing copy, so the user's option array is not modified and no docs change is needed.

### Code Changes

- **Files modified:** `ts/Core/Axis/Axis.ts`, `tests/highcharts/axis/axis-tick-positions.spec.ts`
- **Branch:** `fix/sort-tick-positions`
- **Commit:** `e66fd36c2bcdb1d67f2ebbbc14a296969744c7b2` — `Fixed #23120, sort tickPositions option internally`

---

## Testing Strategy

- [x] `npx playwright test tests/highcharts/axis --project=highcharts --workers=1` — 2 passed
- [x] `QUNIT_TEST_PATH='unit-tests/axis/*' npx playwright test --project=qunit` — 42 passed
- [x] Pre-commit hook: `npx gulp test --modified`, `npm run test-node` — 490 tests passed
- [x] `npx tsc -p ts --noEmit` and `npx tsc -p ts/masters-es5 --noEmit` — passed
- [x] ESLint on both changed TS files — passed
- [x] Bundle size checked: `highcharts.src.js` +4 B gzip (+95 B raw)
- [ ] Firefox/WebKit test runs — not run locally

---

## Implementation Notes

The PR includes Highcharts' required disclosure directly below the first paragraph: `AI assistance: substantial (OpenCode / DeepSeek V4.1 Flash)`, plus an `Assisted-by` commit trailer. The test covers sorted input, unsorted input, largest-value-first, rendered labels, and non-mutation of the input array.

---

## Pull Request

**PR Link:** https://github.com/highcharts/highcharts/pull/25857  
**Status:** Open — awaiting maintainer review / workflow approval

---

## Learnings & Reflections

- Practiced tracing a regression in axis tick trimming/rendering and fixing it at the option boundary.
- Learned to verify non-mutation/backwards-compatible behavior with regression tests.
- Gained experience with Highcharts' Playwright/QUnit test setup and bundle-size checks.

## Resources Used

- [highcharts/highcharts issue #23120](https://github.com/highcharts/highcharts/issues/23120)
- [highcharts/highcharts pull request #25857](https://github.com/highcharts/highcharts/pull/25857)

---
---

# Round 2 Research Notes

Parallel research subagents scanned popular JS/TS, Python, Rust, and Go/Java repositories, checking assignees, linked/open PRs, comment and issue-body claims, maintainer guidance, local testability, and AI-contribution policies.

Excluded during research:

- **AI-policy restrictions:** Alacritty (LLM ban), Meilisearch (generative AI ban), clap (approval/restrictions and completion-script AI ban), Starship (AI ban on `good first issue`), Bevy/Pixi (human-written prose/vouch requirements), Nuxt (agents must not open PRs/write PR text), PyMC/Sphinx/Python repos with collaborator-only PRs or human-prose requirements.
- **Self-claimed in issue body:** Tiptap #9173 and #9174.
- **Already fixed/no longer reproduces:** Dash #3624, Dagster #6238, JupyterLab #14347, aiohttp #11235, Dask distributed #8303.
- **Contested/stale design:** Yarn #7146, Vitest #9074, Vuetify #21430, NLTK #1962, freezegun #243.

Selected and implemented: Moby #48408, gitui #2556, and Highcharts #23120.

---
---

# Contribution 7: Unique pager IDs for concurrent fake pagers

**Contribution Number:** 7  
**Issue:** https://github.com/Azure/azure-sdk-for-go/issues/28333  
**Status:** Submitted — Awaiting Review  
**Pull Request:** https://github.com/Azure/azure-sdk-for-go/pull/28336  
**Tracking issues:** [Research #14](https://github.com/developer-az/su26-ai301-contribution/issues/14) · [Work #15](https://github.com/developer-az/su26-ai301-contribution/issues/15) · [Testing #16](https://github.com/developer-az/su26-ai301-contribution/issues/16) · [Review #17](https://github.com/developer-az/su26-ai301-contribution/issues/17)

---

## Why I Chose This Issue

The Azure SDK for Go is a widely used Microsoft-backed cloud SDK, and this was a concrete bug in its `azcore/fake` test infrastructure. The issue was maintainer-authored, unassigned, had no open PR, and its `AGENTS.md` explicitly allows AI-assisted code, tests, and PR contributions without a human-only prose restriction.

---

## Understanding the Issue

### Problem Description

`sdk/azcore/fake` appended static `/fake_page_<N>` continuation suffixes to fake pager links, and `sdk/azcore/fake/server` sanitized those suffixes so generated fake servers tracked active `PagerResponder`s by request path only. Starting a second pager for the same operation/path before the first finished collided with the existing responder, so the second pager consumed the first pager's pages.

### Expected Behavior

- Continuation links carry a unique pager ID per responder.
- Fake servers can distinguish initial requests from continuation requests and route continuations by pager ID.
- Existing generated fake servers remain compatible via legacy suffix sanitization.
- Existing single-pager behavior is preserved.

### Affected Components

- `sdk/azcore/fake/internal/exported/fake.go`
- `sdk/azcore/fake/server/server.go`
- `sdk/azcore/CHANGELOG.md`

---

## Reproduction Process

The issue describes concurrent pagers and abandoned pagers sharing a path. The new tests reproduce both scenarios with a fake pager server and verify each pager receives its own pages and continuation links.

---

## Solution Approach

### Proposed Solution

- Assign each `PagerResponder` a process-unique numeric ID on first use via an atomic counter.
- Format continuation links as `<path>/fake_page_<pagerID>_<pageNum>` (preserving query parameters).
- Export `server.PagerID(path)` and `server.PagerResponderID(pager)` helpers for fake servers to route initial and continuation requests by ID.
- Update `SanitizePagerPath`/`SanitizePagerPollerPath` to strip both legacy `/fake_page_<N>` and new `/fake_page_<pagerID>_<pageNum>` suffixes, keeping existing generated fake servers compatible.
- Add changelog entry and deterministic tests.

### Code Changes

- **Files modified:** `sdk/azcore/fake/internal/exported/fake.go`, `sdk/azcore/fake/server/server.go`, `sdk/azcore/fake/internal/exported/fake_test.go`, `sdk/azcore/fake/server/server_test.go`, `sdk/azcore/CHANGELOG.md`
- **Branch:** `fix/azcore-fake-pager-ids`
- **Commit:** `9b75ae72c7d445d4bb5ed8423fd18005aae9d5a0`

---

## Testing Strategy

- [x] `cd sdk/azcore && go test ./fake/...` — passed
- [x] `cd sdk/azcore && go test ./...` — passed
- [x] `cd sdk/azcore && go vet ./fake/...` — passed
- [x] Tests cover concurrent pagers, abandoned pager + new pager, unknown continuation IDs, stable/unique ID helpers, legacy sanitization, and link parsing.

The Microsoft CLA check passed. [Azure Pipelines build 7237977](https://dev.azure.com/azure-sdk/29ec6040-b234-4e31-b139-33dc4287b756/_build/results?buildId=7237977) reported 3,220 tests passed and zero failures.

---

## Implementation Notes

The PR follows `AGENTS.md` and notes the AI-assisted preparation. The separate fake-server emitter change remains tracked in `Azure/typespec-azure#6542`; existing generated fake servers keep working but only servers adopting the new helpers gain concurrent-pager isolation. `sdk/samples/fakes` pins a published `azcore` version and will need its expected `/fake_page_1` output updated when dependencies are bumped.

---

## Pull Request

**PR Link:** https://github.com/Azure/azure-sdk-for-go/pull/28336  
**Status:** Open — awaiting maintainer review

---

## Learnings & Reflections

- Learned how fake pager/continuation link routing works in Azure SDK's `azcore/fake` test framework.
- Practiced preserving backward compatibility while adding API helpers and unique identifiers.
- Gained experience writing deterministic concurrency/state tests for fake servers.

---

## Resources Used

- [Azure/azure-sdk-for-go issue #28333](https://github.com/Azure/azure-sdk-for-go/issues/28333)
- [Azure/azure-sdk-for-go pull request #28336](https://github.com/Azure/azure-sdk-for-go/pull/28336)
- [Azure/typespec-azure emitter tracking #6542](https://github.com/Azure/typespec-azure/issues/6542)

---
---

# Contribution 8: Accept JSON2 columns in `json_to_string`

**Contribution Number:** 8  
**Issue:** https://github.com/GreptimeTeam/greptimedb/issues/12056  
**Status:** Submitted — Awaiting Review  
**Pull Request:** https://github.com/GreptimeTeam/greptimedb/pull/12059  
**Tracking issues:** [Research #14](https://github.com/developer-az/su26-ai301-contribution/issues/14) · [Work #15](https://github.com/developer-az/su26-ai301-contribution/issues/15) · [Testing #16](https://github.com/developer-az/su26-ai301-contribution/issues/16) · [Review #17](https://github.com/developer-az/su26-ai301-contribution/issues/17)

---

## Why I Chose This Issue

GreptimeDB is a modern Rust distributed time-series/observability database. This fresh maintainer-authored bug had an exact SQL reproduction, a focused crate-level fix, deterministic SQLness/unit tests, and a contribution policy that permits AI-assisted PRs when the author understands the change and calls out assumptions/unknowns.

---

## Understanding the Issue

### Problem Description

`json_to_string(j)` failed during planning for a `JSON2` column:

```text
Failed to coerce arguments ... coercion from Struct() to the signature Uniform(1, [Binary, LargeBinary, BinaryView]) failed.
```

`JSON2` columns are planned as an empty `Struct`, while the whole-column read produces JSONB binary at execution. `JsonToStringFunction` only accepted `Binary`, `LargeBinary`, and `BinaryView`, so planning failed.

### Expected Behavior

`json_to_string(j)` returns the JSON text of the `JSON2` value, matching legacy `JSON` behavior.

### Affected Components

- `src/common/function/src/scalars/json/json_to_string.rs`
- SQL regression tests under `tests/cases/standalone/common/types/json/`

---

## Reproduction Process

### Steps to Reproduce

```sql
CREATE TABLE j2t (ts TIMESTAMP TIME INDEX, j JSON2, j1 JSON);
INSERT INTO j2t VALUES (1, '{"a":{"b":1},"c":"x"}', '{"a":{"b":1},"c":"x"}');
SELECT json_to_string(j1) FROM j2t;
SELECT json_to_string(j) FROM j2t; -- planning error before fix
```

### Reproduction Evidence

The new SQLness case failed pre-fix with the exact coercion error from the issue and passes after the signature fix.

---

## Solution Approach

### Proposed Solution

Add `DataType::Struct(Fields::empty())` to `JsonToStringFunction`'s signature, matching `json_object_keys`, because JSON2 columns are planned as an empty struct and execute as JSONB binary. Add a SQL regression case covering plain JSON2, hinted JSON2 with an expanded path, SQL `NULL`, and legacy JSON before and after a flush.

### Code Changes

- **Files modified:** `src/common/function/src/scalars/json/json_to_string.rs`, `tests/cases/standalone/common/types/json/json2_to_string.sql`, `tests/cases/standalone/common/types/json/json2_to_string.result`
- **Branch:** `fix/json-to-string-json2`
- **Commit:** `9c65637` — `fix(function): accept JSON2 columns in json_to_string`

---

## Testing Strategy

- [x] `cargo test -p common-function json_to_string --lib` — 1 passed
- [x] `cargo test -p common-function scalars::json --lib` — 29 passed
- [x] `cargo sqlness bare -t json2_to_string` — standalone and distributed passed
- [x] `cargo sqlness bare -t ':json$'` — legacy JSON cases passed in standalone and distributed
- [x] `cargo fmt --all -- --check` — passed
- [x] `cargo clippy -p common-function --all-targets --all-features -- -D warnings` — passed
- [ ] Full workspace test suite — not run

Tests required a temporary `protoc` 23.4 binary via `PROTOC` because the system `protoc` was missing; no repository files were changed for that.

---

## Implementation Notes

The PR is a draft and notes constraints explicitly: the fix relies on whole-column JSON2 reads producing `Binary` JSONB before execution (verified in standalone and distributed SQL tests, not every custom scan path), and the signature accepts only the empty `Struct` used for JSON2 planning, not arbitrary structs.

---

## Pull Request

**PR Link:** https://github.com/GreptimeTeam/greptimedb/pull/12059  
**Status:** Open — awaiting maintainer review

---

## Learnings & Reflections

- Learned how GreptimeDB plans JSON2 columns as empty structs while executing them as JSONB binary.
- Practiced focused Rust crate testing plus SQLness standalone/distributed integration testing.
- Learned to document scope constraints/unknowns clearly in the PR per GreptimeDB's AI-assisted contribution guidance.

---

## Resources Used

- [GreptimeTeam/greptimedb issue #12056](https://github.com/GreptimeTeam/greptimedb/issues/12056)
- [GreptimeTeam/greptimedb pull request #12059](https://github.com/GreptimeTeam/greptimedb/pull/12059)
- [GreptimeDB CONTRIBUTING AI-assisted policy](https://github.com/GreptimeTeam/greptimedb/blob/main/CONTRIBUTING.md#ai-assisted-contributions)

---
---

# Round 3 Research Notes

Parallel research subagents scanned AI/ML infrastructure, cloud-native/security/devtools, modern JS/edge/runtimes, and databases/streaming/compilers/systems.

Excluded during research:

- **AI/ML:** No implementation-ready issue cleared all policy/claim/testing gates. `semantic-router#11057` is concrete and locally testable but only `accepted`, not `ready-for-dev`/claimable; `Daft#7379` has unresolved credential API/reporter ownership; `arrow-rs#5480` is design-ambiguous/old; other projects had AI-text restrictions (Meilisearch, Qdrant, OpenAI, Ray), collaborator-only PRs, open PRs, or GPU/external-service requirements.
- **Cloud-native:** Pulumi #25237 requires human review/editing before submission and has weaker triage provenance; Karpenter #9702/#9616 and Envoy Gateway #7878 were design-gated or tooling/DX-focused; Azure #28333 was selected.
- **JS/edge:** Qwik #9889 was already fixed on current `main` by commit `c5e42552` (verified with Playwright dev/prod reproduction); Tiptap issues were self-claimed; many modern repos restrict AI-written PR text or require human-only vouch/review.
- **Databases/compilers:** GreptimeDB #12056 selected; RisingWave #19952, DataFusion #15889, Telegraf #17243, and GreptimeDB #12057 remain unclaimed alternatives or share scope/design tradeoffs.

Selected and implemented: Azure SDK for Go #28333 and GreptimeDB #12056.

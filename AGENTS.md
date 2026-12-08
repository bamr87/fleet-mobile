<!-- kit: sdlc v0.2.0 · AGENTS.md is the CANONICAL agent instructions file (decision D4, UPS-AGENT-07/08).
     Keep these six `##` headings (UPS-AGENT-07 checks they exist, in any order; add your own headings as needed). CLAUDE.md is a pointer to this file and carries no rules of its own. -->

# fleet-mobile

> fleet-mobile's direction is to become the ultimate open home for all things mobile fleet operations: data, tools, resources and transparency, with a Kotlin Multiplatform console for bot runs, CI and PRs, for everyone ([constitution](docs/constitution.md) §1).

## What this repo is

Kotlin Multiplatform app to monitor the bamr87 fleet's bots, CI and PRs from a phone. The fleet console in your pocket: shared Kotlin logic for Android and iOS showing bot runs, CI status and PRs waiting on review.

**Read [docs/constitution.md](docs/constitution.md) first.** "Done" for a change means: CI green, the feature catalog entry and PRD block updated in the same PR, and a human merged it.

## Stack & commands

Kotlin Multiplatform (Kotlin plugin version in `build.gradle.kts`), JVM target only so far. Needs JDK 17+ and a current Gradle on `PATH`; the repo ships no Gradle wrapper by fleet policy.

```bash
gradle --no-daemon :shared:jvmTest                          # the CI build and tests
gradle :shared:jvmTest --tests 'dev.bamr87.fleet.FleetStatusTest'   # one test class
python3 tools/unwrap-prose.py --check                       # the markdown-oneline gate
python3 <bamr87/bamr87>/tools/conformance.py check .        # the Universal Project Standard check (advisory here)
```

## Layout

- `docs/` — constitution, amendments, ADRs
- `features/features.yml` — the feature catalog (prefix `FMOB-`)
- `PRD.md` — requirements (FRn/NFRn) and the phased roadmap
- `.github/` — CI, the `@claude` handler, the `evolve` lane (off by default), issue forms
- `.claude/agents/builder.md` — the role the evolve lane runs as
- `shared/` — the Kotlin Multiplatform module: `src/commonMain/kotlin/dev/bamr87/fleet/` (fleet status model) and `src/commonTest/` (its tests)
- `fleet.manifest.yml` — this repo's AI lanes in the fleet `fleet/v1` vocabulary
- `tools/` — vendored fleet helpers (`unwrap-prose.py`); copy from the hub, do not rewrite

## Conventions

- **Backlog of record:** GitHub Issues with the fleet labels. Pick up issues labelled `agent:ready`; never touch `agent:hold` or `human-review`. <!-- File-backlog repos: "BACKLOG.md (append-only, BL-YYYYMMDD-NN), declared in .github/sdlc.yml" -->
- **Definition of Done:** the checklist in `.github/pull_request_template.md` (the fleet default is inherited when the repo has none). Every box is ticked before merge.
- **Decisions:** ADRs in `docs/adr/NNNN-slug.md`, indexed in `docs/adr/README.md`. Add one for anything hard to reverse.
- **Commits:** Conventional Commits (`feat fix docs style refactor test chore perf ci build`). The PR title is the squash subject.
- **Branches:** `feature/`, `fix/`, `docs/`, `refactor/`, `test/` or `chore/` off `main`.
- **Changelog:** `CHANGELOG.md` is written by release-please from the PR titles. Never edit it, or a version number, by hand.
- **Never:** push to `main` directly, commit lockfiles or secrets, suppress type errors, leave empty exception handlers, or edit generated files by hand.

## Fleet context

Continuous evolution: the hub's weekly repo-evolution loop and backlog fan-out open PRs here (never merge); the local `evolve` lane builds the next `status: planned` feature only when the `EVOLVE_ENABLED` repo variable is `true`.

Member of the bamr87 fleet. The standards live in the hub: <https://github.com/bamr87/bamr87/tree/main/specs> (the Universal Project Standard). The repo's SDLC declaration is `.github/sdlc.yml`. Commit here first; the hub bumps its submodule pointer afterwards.

## Standard deviations

none
<!-- Or one line per waived row, matching .github/sdlc.yml `deviations:`:
- UPS-WORK-07 waived until 2027-01-01: reason -->

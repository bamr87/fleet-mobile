# fleet-mobile

> The fleet console in your pocket: a Kotlin Multiplatform app to monitor the bamr87 fleet's bots, CI and PRs from a phone.

## What this repo is

Shared Kotlin logic for Android and iOS showing bot runs, CI status and PRs waiting on review. Today it is the shared module only (`shared/`), with its JVM tests. The roadmap is the requirements list in [PRD.md](PRD.md), in build order: pick the earliest requirement not yet shipped.

"Done" for a change means: CI green, the PRD requirement marked shipped when one ships, and a human merged it.

## Stack & commands

Kotlin Multiplatform (Kotlin plugin version in `build.gradle.kts`), JVM target only so far. Needs JDK 17+ and a current Gradle on `PATH`; the repo ships no Gradle wrapper by fleet policy.

```bash
gradle --no-daemon :shared:jvmTest                                  # the CI build and tests
gradle :shared:jvmTest --tests 'dev.bamr87.fleet.FleetStatusTest'   # one test class
```

## Layout

- `shared/` — the Kotlin Multiplatform module: `src/commonMain/kotlin/dev/bamr87/fleet/` (fleet status model) and `src/commonTest/` (its tests)
- `PRD.md` — requirements (FRn/NFRn), the roadmap
- `.github/workflows/` — `ci.yml` (the fleet's standard CI plus the Gradle build) and `claude.yml` (the `@claude` handler)

## Conventions

- **Backlog of record:** GitHub Issues.
- **Commits:** Conventional Commits (`feat fix docs style refactor test chore perf ci build`). The PR title is the squash subject.
- **Branches:** `feature/`, `fix/`, `docs/`, `refactor/`, `test/` or `chore/` off `main`.
- **Changelog:** `CHANGELOG.md` is never edited by hand.
- **Never:** push to `main` directly, commit lockfiles or secrets, suppress type errors, or leave empty exception handlers.

## Fleet context

Member of the bamr87 fleet at the `experiment` tier, so it carries the lite kit only (hub constitution § 36.5): README, LICENSE, this guide, CI and the `@claude` handler. The governance, SDLC, conformance and evolve kits return when the app ships to users. Standards: <https://github.com/bamr87/bamr87/tree/main/docs/specs>. Commit here first; the hub bumps its submodule pointer afterwards.

## Standard deviations

none

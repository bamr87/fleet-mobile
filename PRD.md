# Product Requirements Document (PRD): fleet-mobile

> Kotlin Multiplatform app to monitor the bamr87 fleet's bots, CI and PRs from a phone.

Open work is tracked in [GitHub Issues](https://github.com/bamr87/fleet-mobile/issues); the requirements below are the roadmap, in build order.

## 1. Overview

The fleet console in your pocket: shared Kotlin logic for Android and iOS showing bot runs, CI status and PRs waiting on review.

| Version | Date | Notes |
| --- | --- | --- |
| 0.1 | 2026-10-28 | Initial requirements and phased roadmap (repo foundation). |
| 0.2 | 2026-12-05 | Planned FR7-FR10 from the fleet deep dive (bot runs, zer0-id sign-in, offline snapshot, deep links to GitHub). |
| 0.3 | 2026-12-18 | Lite kit (hub constitution § 36.5): the feature catalog and governance files are gone; FR1, FR2 and NFR1 have shipped, the rest is planned. |


## 2. Goals

- Shared KMP core that reads fleet status (hub _data / GitHub API)
- Compose Multiplatform UI for Android and iOS
- Push notifications for failing CI and PRs needing review

Non-goals (near term): production hosting, paid services, anything outside the roadmap below without a PRD change.

## 3. Users

- The maintainer, learning kotlin multiplatform architecture, compose multiplatform ui by building.
- Agents working through the `@claude` handler, one reviewed PR at a time.
- Fleet tie-in: Mobile front end for the hub console, harness registry and fleet activity log; signs in through zer0-id.

## 4. Requirements

Phases are the build order: an agent picks the earliest unserved requirement first.

### 4.1 Phase 1 — Foundation

- FR1: Shared Kotlin module with a fleet status model and unit tests (JVM target) — shipped
- FR2: Gradle build of the shared module in CI — shipped

### 4.2 Phase 2 — Core

- FR3: Ktor client fetching hub fleet data
- FR4: Android app shell with a repo status list
- FR9: Offline snapshot of the last good fleet data, with a visible freshness stamp ([#26](https://github.com/bamr87/fleet-mobile/issues/26))
- FR10: Deep links from a repo row or notification to the PR or failing run on GitHub ([#27](https://github.com/bamr87/fleet-mobile/issues/27))

### 4.3 Phase 3 — Fleet integration

- FR5: iOS target and Compose Multiplatform UI
- FR6: Notifications for failing CI and review requests
- FR7: Bot-run (AI lane) status view: each repo's declared lanes, switch state and last run ([#24](https://github.com/bamr87/fleet-mobile/issues/24))
- FR8: Sign-in through zer0-id (OIDC, Authorization Code + PKCE) before any authenticated data ([#25](https://github.com/bamr87/fleet-mobile/issues/25))

### 4.4 Non-functional

- NFR1: CI (`.github/workflows/ci.yml`, the fleet standard gate) passes on every PR.
- NFR2: No secrets or credentials are committed; configuration comes from environment variables.
- NFR3: No autonomous lane runs here; agent work arrives through the `@claude` handler as pull requests.

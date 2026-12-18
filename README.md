# Friday13 AI Labs

An independent app studio. We build LLM-powered product features and the software around them: shared APIs, evaluation tooling and offline-first apps, combining product development with coding-agent workflows and human release approval.

Our product code is private. What you can read today: **[rec-eval-harness](https://github.com/friday13ailabs/rec-eval-harness)**, a small evaluation harness for taste-based recommenders (synthetic data, with a popularity control and a title-verification check).

## Selected work

| Project | Engineering focus | Status |
|---|---|---|
| **MovieRadar** | Movie and TV tracking with recommendations from watch history. Next.js serves the web UI and a shared REST/SSE API; an Expo mobile client uses the same backend. Hidden-gem discovery, mood-based picks, streaming chat. | iOS in review |
| **Perfecting** | Flutter cooking iteration journal with an offline core. Optional AI features sit behind versioned consent and the user's own provider key, kept in OS secure storage. | iOS in preparation |
| **BookHaltung** | Local-first Flutter app for landlords: meter readings, running costs, utility-cost statements. Stored statement snapshots and exact-cent regression tests keep issued calculations reproducible. | [Live on the App Store (DE)](https://apps.apple.com/de/app/bookhaltung/id6821412902) |

## Engineering decisions

- **Evaluate recommendations against a baseline.** MovieRadar's eval harness measures held-out-favorite recall and TMDB title resolution, includes a non-personalized popular-title control, and records model, dataset version and repeated runs. Current dataset: three taste profiles, fifteen held-out favorites. A small personal benchmark, not a claim of general recommendation quality.
- **Make consent an application boundary.** Perfecting routes AI features through a gateway that checks that AI is enabled and that consent matches the current disclosure. Tests cover disabled AI, outdated consent and consent changing between calls. The core journal works without AI.
- **Give coding agents explicit constraints.** Written task scopes, separate author and reviewer agents, tests, and human approval before release. Receipts and review findings make the work inspectable.
- **Protect existing records.** BookHaltung checks that code changes never alter previously issued calculations.

**Stack:** TypeScript, Next.js, Expo/React Native, Prisma/PostgreSQL, REST/SSE, Flutter/Dart, SQLite.

## Open source

- **[rec-eval-harness](https://github.com/friday13ailabs/rec-eval-harness)** — a small, dependency-free TypeScript harness for evaluating taste-based recommenders, with a popularity control, a title-verification (anti-hallucination) check and synthetic data. MIT.
- **[awesome-post-quantum-migration](https://github.com/friday13ailabs/awesome-post-quantum-migration)** — a checked list for moving to post-quantum cryptography: the NSA advisory, NIST standards (ML-KEM, ML-DSA), government migration guides, who already supports PQC, scanners, libraries and books.

## Find us

- Website: [friday13ailabs.com](https://friday13ailabs.com)
- Open list: [awesome-post-quantum-migration](https://github.com/friday13ailabs/awesome-post-quantum-migration)
- Legal notice (Impressum): [friday13ailabs.com/impressum](https://friday13ailabs.com/impressum)

# ai-workflow — references

Lookup facts about the working environment and project conventions. No judgement here.

## Memory and artifact layout

- `AGENTS.md` — binding rules, grouped by execution stage; agent-maintained.
- `memory-bank/index.yaml` — path-only knowledge index; locate, then read the target file.
- `memory-bank/projectbrief.md` — goal, scope, milestones.
- `memory-bank/techContext.md` — stack, versions, package structure.
- `memory-bank/systemPatterns.md` — cross-cutting architecture and conventions.
- `memory-bank/activeContext.md` — recent rounds (30-day hot window).
- `memory-bank/progress.md` — version milestone ledger.
- `memory-bank/decisions.md` — decision history and alternatives.
- `memory-bank/implementation-plan.md` — phase plan.
- `memory-bank/domains/` — domain knowledge graph; see `domains/README.md`.
- `memory-bank/archive/` — frozen timeline history; exempt from the 200-line limit.
- `memory-bank/docs/` — historical design snapshots (read-only history).
- `.omp/README.md` — layout authority for AI working artifacts (gitignored).
- `.omp/plans/<feature>-plan.md` — plans (no date directory; `Date:` inside the file).
- `.omp/requirements/<YYYY-MM-DD>/` — requirement drafts for sibling repos (Chinese).
- `.omp/delivery/<YYYY-MM-DD>/`, `.omp/qa/<YYYY-MM-DD>/`, `.omp/design/` — reports, QA guides, design drafts.

## Git facts

| Item | Value |
| --- | --- |
| Working branch | `develop` (all development, includes AI files) |
| Production branch | `master` (non-AI commits only, cherry-picked one by one) |
| Read-only git ops | `status`, `log`, `diff`, `show` |
| Never without explicit ask | `add`, `commit`, `push`, `rebase`, `merge`, `reset`, `tag`, `stash` |
| Forbidden outright | `git reset` restoring the tree to an earlier state |
| Commit order | code → version bump → AI memory (separate commits, same branch/PR) |
| Branch naming | `<type>/<kebab-purpose>` (no `Rxx`/phase/issue numbers in the name) |
| Worktrees | `.worktrees/<kebab-purpose>-<role>/`, removed when the lane closes |

Master AI-content paths (must not appear on `master`): `AGENTS.md`, `memory-bank/`, `.agents/`,
`.opencode/`, `.omp/`, `.plans/`, `SKILL_GRAPH.md`. Non-AI paths: `src/`, `build.gradle.kts`,
`gradle/`, `scripts/`, `README.md`, `docs/`, `CONTRIBUTING.md`.

## Build and CI facts

- Kotlin/JVM 25; JetBrains IDE 2026.1+ (Build 261+); Gradle wrapper; IntelliJ Platform Gradle Plugin.
- `.github/workflows/ci.yml`: `./gradlew build -x test`, `./gradlew test`, `./gradlew check` on PRs
  targeting `master`.
- `.github/workflows/qodana_code_quality.yml`: Qodana scan on PRs targeting `master` and manual dispatch.
- There is no PR-hygiene workflow in this repository; AGENTS §2.3 rules are checked manually.
- Version single source: `gradle/libs.versions.toml` → `pluginVersion` (currently `0.22.1`).
- Release artifacts: annotated tag `v<pluginVersion>` + GitHub Release on the exact `master` commit;
  last release `v0.8.10` (legacy), versions `0.9.0`–`0.22.1` have no tag/Release yet (0.22.1 tag pending authorization).
- README version badge must match `pluginVersion`.

## Domain inventory

| Domain | Covers |
| --- | --- |
| [`sync-protocol`](../sync-protocol/meta.md) | Cloud sync protocol, LWW, cursors, pages, upsert, tombstones, self-heal |
| [`stats-aggregation`](../stats-aggregation/meta.md) | Statistics semantics, union merge, owner isolation, chart layers |
| [`ai-workflow`](./meta.md) | This domain — how the agent works in this repo |

## Commands used routinely

| Task | Command |
| --- | --- |
| Unit tests | `./gradlew test` |
| Full build | `./gradlew build` |
| Static checks | `./gradlew check` |
| Emergency stale-class run | `./gradlew test --no-build-cache --rerun-tasks` |
| Run plugin IDE | `./gradlew runIde` (or configured run configuration) |
| Version lookup | `grep -n pluginVersion gradle/libs.versions.toml` |

## Cross-repo read-only

- `../ctt-server` — backend source of truth for sync/API contracts; never modify.
- `../ctt-web` — frontend sibling; never modify.

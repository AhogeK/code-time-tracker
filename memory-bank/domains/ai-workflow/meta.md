# ai-workflow — meta

## Boundary

How the agent behaves **inside this repository**: where knowledge lives, how it is kept honest,
how work is versioned and committed, how changes are verified, and what is allowed to be touched.

This domain is about the working process, not the plugin product. Product knowledge lives in
`sync-protocol` and `stats-aggregation`.

**In scope**: memory/knowledge upkeep, versioning, commit granularity, branch policy, verification
evidence, read-only sibling repositories, resource ownership.

**Out of scope**: sync protocol and local data schema (`sync-protocol`), statistics semantics and
chart data (`stats-aggregation`), UI rendering details.

## Owned paths

| Path | Role |
| --- | --- |
| `AGENTS.md` | Binding rules (sections 0–9). Agent-maintained. |
| `memory-bank/index.yaml` | AI-facing path index; locates knowledge, never states facts. |
| `memory-bank/*.md` | Timeline layer: status, progress, cross-cutting patterns. |
| `memory-bank/domains/` | Domain layer: durable knowledge graph. |
| `memory-bank/archive/` | Frozen history moved out of the timeline layer. |
| `.omp/` | Gitignored AI working directory; layout is defined by `.omp/README.md`. |

## Terminology

| Term | Meaning |
| --- | --- |
| Timeline layer | `activeContext.md` / `progress.md` / `decisions.md` — chronological history. |
| Domain layer | `memory-bank/domains/<domain>/` — durable judgement, never a changelog. |
| Cross-cutting | Conventions that apply everywhere → `systemPatterns.md`. |
| AI content | Files excluded from `master`: `memory-bank/`, `AGENTS.md`, `.agents/`, `.opencode/`, `.omp/`. |
| Task-level rule | A user instruction governs one task; it is not standing authorization to commit. |
| Evidence | A measured value, test output, command log or screenshot — not "it should work". |

## Where to start

- About to change anything → `scenarios.md` (which flow applies).
- Deciding how to record knowledge → `principles.md`.
- Committing / versioning / syncing `master` → `practices.md`, then `AGENTS.md` §2/§6.
- Looking up a path or command → `references.md`.

## Verification baseline

- Checked against source: this repo's `AGENTS.md`, `memory-bank/`, `.omp/README.md`, `.github/workflows/`,
  `gradle/libs.versions.toml`, and git history · last content change **2026-12-17**
  (AGENTS architecture refactor: R-numbered rules → sectioned rules; index and ai-workflow domain added).
- Coverage: memory layout, commit/master sync rules, local build commands, version location.
- Known drift: none recorded at this baseline; re-check when `AGENTS.md` or build/CI files change.

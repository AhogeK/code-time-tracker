# ai-workflow — practices

## Commit shapes

```text
feat(sync): replay failed pull pages and accept gzip responses
chore: bump version to 0.22.0
docs(memory-bank): record pull replay, gzip and build determinism
```

- Code commit first, version bump second, AI memory commit third; never mix a version bump into a
  feature commit or put memory into a code commit.
- `master` receives only cherry-picked non-AI commits; run the build after the sync.

## Verification recipes

| Purpose | Command / method |
| --- | --- |
| Unit tests | `./gradlew test` |
| Full build | `./gradlew build` |
| Static checks | `./gradlew check` |
| Stale test classes | `./gradlew test --no-build-cache --rerun-tasks` |
| IDE UI check | `runIde` → click the changed screen; capture evidence |
| Version source | `grep -n pluginVersion gradle/libs.versions.toml` |
| Master AI check | `git ls-tree -r --name-only master \| grep -E '^(AGENTS\|memory-bank\|\.agents\|\.opencode\|\.omp)'` |

`compileTestKotlin` is kept out of the build cache and `kotlin.incremental=false` is set because a
signature change can otherwise resurrect old test bytecode (`NoSuchMethodException`). `rm -rf build`
does not fix it; use `--no-build-cache --rerun-tasks` only as an emergency.

## Version, tag and GitHub Release

- A completed product version gets an annotated tag `v<pluginVersion>` on its exact `master` commit
  and a matching GitHub Release with English notes. Never move/delete/reuse a released tag.
- Release notes state changes, compatibility/platform requirements and verification evidence.
- Docs/AI-only rounds do not produce a product release; never invent notes for old unreleased versions.
- Check the release state with `git tag --list` and `gh release list --limit 20` before tagging.

## Version and README

- `gradle/libs.versions.toml` → `pluginVersion` is the single source; `build.gradle.kts` reads
  `libs.versions.pluginVersion`. No other file hardcodes the version.
- Bug fix → PATCH, feature → MINOR, breaking → MAJOR (ask first). No `-SNAPSHOT` suffix for this
  JetBrains plugin artifact.
- Update the README version badge and `activeContext.md` whenever the version changes.
- Pure documentation/memory rounds do not bump the version.

## Requirement reports

- One requirement = one new file under `.omp/requirements/<YYYY-MM-DD>/<topic>.md` (Chinese).
- Sections: 现状 / 期望 / 理由 / 影响面 / 验收标准. Cite controller/DTO/source lines in
  `../ctt-server`.
- Do not edit the sibling repository, even when the gap is obvious; the report goes to the user.

## Memory mechanics

- `activeContext.md` is a 30-day hot window; archive old entries and keep a pointer.
- `progress.md` is a milestone ledger (version → delivered capability), not a changelog.
- `decisions.md` records the reasoning and alternatives of a decision; current rules live in
  `memory-bank/domains/`.
- Every domain has `meta.md`, `principles.md`, `scenarios.md`, `practices.md`, `references.md`.
  `meta.md` must state the verification baseline and known drift.
- `memory-bank/index.yaml` is path-only; never put line counts or conclusions in it.

## Build cache trap

A Kotlin signature change can leave old test classes in the cache and produce `NoSuchMethodError`
under `clean test`. The repo config already disables cache/incremental reuse for test compilation;
do not re-enable it to speed up local tests. If it still happens, run the emergency command above
and record the evidence.

## Resource hygiene

- Record PIDs of long-running processes; cleanup only those PIDs.
- Browser checks follow `AGENTS.md` §3.3/§7: user profile, owned group, no incognito, clean tabs and
  stop the daemon; report what was closed.
- Do not leave `.omp/` temp files or detached processes at the end of a round.

# ai-workflow — scenarios

## S1. Session start

1. Read `memory-bank/index.yaml` to locate the files, then read `AGENTS.md`, `projectbrief.md`,
   `techContext.md`, `systemPatterns.md`, `activeContext.md`, `progress.md`.
2. Identify the applicable domain under `memory-bank/domains/` and read its `meta.md`; load the
   scenario/principle/reference file the task needs.
3. Check `git status --short` and the current branch. Confirm the working tree state before editing.
4. Only then plan. If the task spans 3+ steps or several modules, build the todo list and write the
   plan in `.omp/plans/<feature>-plan.md`.

## S2. Changing code

1. Read the whole file and its immediate neighbours; fragments produce local fixes that break global
   invariants.
2. Match existing Repository/Service/Util patterns; do not add a second convention beside one.
3. Update `pluginVersion` in `gradle/libs.versions.toml` and the README badge for code changes.
4. Run `./gradlew test` and the project's relevant checks; add tests for new logic.
5. Update `activeContext.md` (and the affected domain file) in the same round. Stop and report;
   ask for commit authorization.

## S3. Committing

Triggered only by an explicit commit/push instruction.

1. Inspect the diff; remove unrelated `.idea/*` or generated files.
2. Split atomically: **code** → **version bump** → **AI memory** (separate commit, same branch/PR).
3. Use Conventional Commits: `feat(scope): ...`, `fix(scope): ...`, `chore: bump version to X.Y.Z`,
   `docs(memory-bank): ...`; subject ≤72 chars; no AI attribution.
4. On `develop` first; for `master`, cherry-pick only the newly created non-AI commits one by one.
   Never merge the whole develop branch and never cherry-pick an old develop commit.
5. Verify `git show --name-only HEAD` after each commit and `git status` is clean at the end.

## S4. Releasing a version

1. Confirm the version commit is on `master`, `pluginVersion` matches the README badge, and
   `./gradlew build` passed on that exact commit.
2. Create annotated tag `v<pluginVersion>` on that master commit, push the tag, then create the
   GitHub Release with English notes (changes, platform requirements, verification).
3. Tags and releases are immutable; never move, delete or reuse one. Docs/AI-only changes do not
   create a product release.
4. Check for missing historical releases with `git tag --list` and `gh release list`; do not invent
   release content for an unverifiable old commit.

## S5. Contract gap in `../ctt-server`

1. Read the server controller/service/DTO source and confirm the gap with a direct code reference.
2. Write the requirement report in `.omp/requirements/<YYYY-MM-DD>/` (现状 / 期望 / 理由 / 影响面 /
   验收标准) and hand it to the user.
3. Make the plugin compatible first if possible; do not edit the sibling repo.
4. When the server change lands, update `memory-bank/domains/sync-protocol/` and re-run sync tests.

## S6. Memory upkeep after a round

1. Classify: durable fact/rule → domain file; recent history → `activeContext.md`; milestone →
   `progress.md`; decision process → `decisions.md`; nothing new → record nothing.
2. Update the existing entry when the topic exists; never append a second competing version.
3. Keep timeline files ≤200 lines. Over the limit → archive to `memory-bank/archive/` and leave a
   pointer line; never delete facts silently.
4. Add/remove/rename knowledge files → update `memory-bank/index.yaml` in the same round.

## S7. A file has grown beyond its limit

1. Split by nature: durable judgement → domains; history → dated archive; status → short current block.
2. Move the old text verbatim to `memory-bank/archive/YYYY-MM-DD-<topic>.md`; write the header
   `> 冷数据归档。仅供回溯，不再更新。`
3. Leave a pointer in the timeline file; verify archive + remaining line counts before/after.

## S8. Starting/stopping background resources

- Long-running commands run detached with a log file (`nohup ... > log 2>&1 < /dev/null &`); record
  the PID printed by the launcher.
- Stop only PIDs you started and recorded. Never use `pkill`, `killall`, or kill by port; an unknown
  owner stays and is reported.
- Delete temp files/profiles after stopping their process. Final report lists what was stopped.

## S9. Closing a slice

- Reconcile the todo list with reality first; remove finished and stale items.
- Answer with evidence: what changed, why this way, who is affected, how verified, what is still
  unconfirmed.
- Check `git status`; delete accidental temp files; confirm `memory-bank/index.yaml` still resolves.
- Report branch/PR state and the next human action; do not commit without authorization.

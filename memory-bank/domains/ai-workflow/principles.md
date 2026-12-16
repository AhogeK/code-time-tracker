# ai-workflow — principles

## Discussion is not instruction; work is not commit authorization

- A question ("为什么不能…", "你能不能…") asks for analysis. Answer with options and a recommendation;
  do not start editing.
- A work directive ("修复/调整/更新/看下") authorizes **the work only**. Stop and report when the
  work is done; do not commit or push.
- Only an explicit "提交 / commit / 推送 / push" in the current message authorizes git writes, and it
  covers only the changes named in that message. The authorization closes when that action completes.

## Evidence before claim

- The agent's claims need evidence: a test output, compilation result, command log, screenshot or
  exact source line. User-reported state is ground truth; do not waste the turn re-verifying what
  the user already observed.
- Important decisions (architecture, contract, dependency choice, cross-repo request, irreversible
  action) need a primary source with version/environment or an independent review. Unsupported
  judgement is a hypothesis.
- "The code does X, therefore X is the intended business rule" is forbidden; so is "the old doc
  said X, so the code cannot have changed." Check the source and the user's stated intent.

## One fact, one owner

- Durable judgement lives in `memory-bank/domains/`; recent history lives in `activeContext.md`;
  version milestones live in `progress.md`; cross-cutting conventions live in `systemPatterns.md`.
- A fact has one canonical file. Everywhere else links to it instead of repeating it.
- A knowledge file is written in its final form: no placeholders, no `TODO: fill`, no changelog
  voice. A claim whose authority has not been checked is marked `待确认` with what would settle it;
  it is a lead, never a premise.

## Local first; siblings are read-only

- `code-time-tracker` is the only writable repository. `../ctt-server` and `../ctt-web` are read-only.
- When the contract is unclear, read `../ctt-server` source first. If the server needs a change,
  write a Chinese requirement report under `.omp/requirements/<YYYY-MM-DD>/`; do not edit the
  sibling repository.
- The same rule protects `.agents/` inside this repo: it is a skill workspace, not product code.

## Resources belong to their starter

- Only clean processes and temporary files that this session started. Record PIDs at launch; never
  kill by port, name or pattern. If ownership is unclear, leave it and report it.
- Browser sessions use the operator's real profile and owned tabs; never incognito and never
  navigate or close the operator's tabs.

## Rules evolve from repeated pain

- Same problem twice → fix the rule/process, not only the instance. Write the trigger and a way to
  verify the rule fires. Creating a new skill asks the user first.
- Rule changes go in the closest execution section, with no `Rxx` numbering. Update
  `domains/ai-workflow/meta.md` baseline in the same change.

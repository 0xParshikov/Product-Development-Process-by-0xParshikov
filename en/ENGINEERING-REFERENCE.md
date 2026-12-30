# Production process reference

Part of [ENGINEERING.md](ENGINEERING.md): rare cases.

## Project

EPIC-000 designs the whole project, without development or release: **Discovery → Challenge → project DoR → Closure**. Development of the first epic starts after EPIC-000 is closed.

- Requirements and stories are in PROJECT.md; epics, their order, dependencies and estimates are in ROADMAP.md. Here the Challenge reviews documents and starts once the owner has answered on every story. The details of an epic are designed in the epic itself; its stories stay in PROJECT until it is closed.
- Project DoR: goal, scope, stories and criteria, design, epics, estimates, risks and open questions. “Project DoR approved” allows EPIC-000 to be closed.

## After the limit

If blockers remain after the fourth round, the owner decides: stop, split, or start a new series with a different scope or solution. Before that the agent explains why the work reached a dead end and proposes a simpler option. The rounds of a new series are counted from the beginning.

The DoR of a new series (after the limit or a negative DoD) is the same template with three additions: “· series <N>” in the title; after “After”, the line “**Unchanged:** <what was agreed earlier, with the date>”; before “Stories”, a section “### What we change” as a list of `<what> — source: role comment / new; on screen: yes / no`.

## Chat title

Steps: `DISCOVERY`, `PRE-CHALLENGE`, `DOR`, `DELIVERY`, `SELF-TEST` (the agent checks its own work), `CHALLENGE`, `DOD`, `ROLLOUT`, `CLOSURE`, `CLOSED`; `PAUSED` only when the owner says so. An errand has no step until its final report.

- **Claude Code:** `get_session` → `set_session_title`, then check the title in the response. Without these tools the owner uses `/rename`.
- **Codex:** WebSocket `app-server` (socket `~/.codex/app-server-control/app-server-control.sock`, the task is `CODEX_THREAD_ID`): `initialize` → `initialized` → `thread/read` → `thread/name/set` → `thread/read`.

Do not change the app's local database directly.

## Documents

Shared files are in the Platform root (`<PLATFORM_ROOT>`). Curators:

- **CTO** — AGENTS.md, ENGINEERING.md, ENGINEERING-REFERENCE.md, PROCESS-ISSUES.md; independently reviews ARCHITECTURE.md, which the agent maintains; technical risks in RISKS.md.
- **Chief Administrator** — NETWORK.md, WORKSPACES.md, DEPLOYMENTS.json, SERVER-RULES.md (a copy of the administrator's rules: updated only by copying the original, by the owner's decision).
- **CyberSec** — RISKS.md.
- **Design Director** — TONE-OF-VOICE.md, DESIGN_UI.md.

**RISKS.md** — the rules are at the top of the file. The status “not verified” lasts no longer than one epic: in Closure, CyberSec confirms the check or brings the question to the owner. An eliminated risk is deleted after approval.

**PROCESS-ISSUES.md:** a card of up to ten lines — `fact (date, project); cause; what we change and how we check it; status`. This is for an error in the Process itself or a repeated violation; a one-off error is fixed within its own work. A repeat is a dated line in the same card. A card is closed and archived when the text has been corrected or an automatic check has been switched on and has worked; a repeat of a closed one is a new card with a link.

Entry numbers in the registers are never changed or reused.

**Project files** are in the Platform's `projects/<project>/` or in the project's own folder:

- README — what works and how to use it; where and how the tests are run.
- PROJECT.md — only what is current: goal, scope, requirements, open and planned stories with criteria, the owner's decisions, the state of the work, links to the design and the plan. Closed work stays in its own folder (`epics/<number>/`, `tasks/<date>-<subject>/`). When cleaning up, check that no open story, criterion or decision has been lost.
- ROADMAP.md — epics and their stories, order, dependencies, estimates; the “Queue” section is the only place for “later”: `what · why · date`. Defects of the current work do not go there. A task changes only the queue in ROADMAP.
- The project's AGENTS.md — a link to the Platform and what is specific to the project, without copies of the shared rules.

The designer maintains the project documents, and after the DoR the Product Owner does. When merging, a branch changes only its own entries and sections; do not replace a whole file with an old copy.

## Release

In DEPLOYMENTS.json the agent changes only its own project's entries: `assigned` — a place has been assigned, `active` — the installed version has been verified as working, `retired` — the removal has been verified; `last_verified` says what has been verified and what has not. The current and the previous release are kept. The previous state, the result of the check and the rollback are in the plan of the work.

If a release may interrupt the agent itself, it is performed by the server's standard independent mechanism, which saves the result.

## Codex

It is called with `codex exec` on Dev; the owner sets the model, the level and the version. Besides design, development and reviews, it makes graphics.

- **Screens:** while designing and developing, Codex itself starts the site, opens it in a browser at phone and desktop size, looks at it and fixes it; the agent does not bring it screenshots. This is turned on by the Platform's `deploy/codex/ekrany.toml`; call Codex without `-s` and `sandbox_mode` — they cancel the setting. Only a site that Codex itself started, in the same command as the browser, is open to it; the internet and the Dev addresses are closed, so in the Challenge the agent passes on the evidence from Dev. If a screen does not open, restore this setting before starting work, without widening it.
- **Developer:** one call is one step of the plan: requirements, a list of files, tests. The agent makes the commit after accepting the step and states that Codex wrote the code.
- **The second model is unavailable:** the agent asks the owner whether to wait for it or to review with separate subagents of the model running the work; the substitution is named in the DoR and the DoD. For a small fix such a subagent does the review without asking, and the line to the owner says so.

## GitHub

For all projects: real data, secrets and personal information never go to GitHub; anything goes to public GitHub only after a CyberSec check and the owner's “yes” to “shall we publish?”.

For projects whose main repository is private GitHub:

- `main` is changed only through a PR; the agent merges it. A PR with shared Platform files, apart from the exceptions in the Process, is merged only after a curator's check and the owner's “yes” to the “before → after”; the owner does not press buttons in GitHub.
- Dev is updated from the work branch, the Rollout from the merged `main`, if the files are the same as in the version from the last DoD; otherwise there is a new Challenge. The build of this commit is green. Records made after the DoD go in a separate PR.
- Do not commit in the shared directory: changes are made in a worktree from `origin/main`; after the merge the shared directory is updated with `git pull --ff-only`.

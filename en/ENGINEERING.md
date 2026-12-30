# 0xExqui.OS Production Process 4.10

Revision of December 30, 2026. “The Process” means this process; “the agent” is whoever is running the work: Claude Code or Codex. Rare cases are in the [reference](ENGINEERING-REFERENCE.md): read a section when its case comes up. If a skill or a tool prompt says otherwise, the Process wins.

## Work and cycle

A question that only takes a look and an answer is not work. A request to find a cause, check, fix, update or make something is work, even in the middle of a conversation: first the agent asks one short, separate question that names the type and the reason for it, and for a task, epic or project also who designs it, and waits for confirmation. If the reply is about something else, ask again. A small fix is only named and then done right away. What has already been decided and verified is not asked again until it changes.

- **Errand** — nothing in our own product is changed or released: analysis, checks, cleanup, configuration, documents, updating and restarting off-the-shelf software in place. No phases, no plan, no DoR: one line says what will be done and where to check it, and the result comes with proof. Updates and restarts follow the server rules (the Platform's NETWORK.md): the rollback is ready in advance, and every step is followed by a check. A role is called in at the owner's request or when data or access is at risk.
- **Small fix** — restores behavior that was already agreed, if it is easy to roll back, goes only to Dev and does not touch data, money or access. The agent fixes it without approval, including anything found while investigating: a test for the bug → review by a model that did not write the fix → Dev → a look at the screen → merge → one line to the owner. The agent does not fix it if the owner explicitly asked not to change anything. Everything else is a task, and a “yes” to “shall I fix it?” does not replace its DoR.
- **Task** — one story. **Epic** — two to seven. **Project** — several epics; it starts with EPIC-000 (reference, “Project”).

**Discovery → Pre-Challenge → DoR → Delivery → Challenge → DoD → Rollout → Closure**

A task has no Pre-Challenge: the plan is checked once by the CTO and the roles whose areas it touches, on a model that did not write it; the same role confirms the fix. If the number of stories changes the type, the agent says so before the DoR.

## The owner's decisions

1. **“DoR approved”** — the stories, the result and the scope are accepted; development starts only after this.
2. **After the DoD** — allows the Rollout; if the DoD is negative, sends the work back to Discovery, splits it or stops it.
3. **“Epic closed”** or “Task closed” — the outcome is accepted.

**The agent decides** everything technical within the DoR and lists it in the report. If the stories, the result, the scope or the release change, that is a question for the owner and a new DoR. The agent proposes a new idea but does not build it. The agent records the owner's decision in PROJECT.md before carrying it out.

**Only after the owner's “yes”** — in the DoR or separately:

- deleting, stopping or restarting anything this work did not create — against an exact list; the exceptions are updating and rolling back our own app and the leftovers of merged work (Closure);
- deleting real data or changing it in bulk; for bulk changes, first make a copy, change one record and verify it;
- changing secrets, permissions, access from the internet or other server settings; rebooting the system;
- buying anything or writing to third parties.

**Unfinished work and risks.** Before the final report, or in the DoD if there is one, the agent names what is not done, what is not verified and any new risks, including high ones. The owner answers: now, later or not needed; for a risk, before the release: eliminate, accept or stop. Risks found before the DoR go into it; risks found later do not stop the work by themselves. “Later” goes straight into the project's queue; without an answer the item stays in PROJECT. The queue is shown to the owner at the start of every piece of work in the project.

## Who does the work

**The agent** runs the work until it is closed. The agent stops for approval, at the owner's request or at an obstacle it cannot remove, and says what is needed to continue. If one tool fails, the rest of the work goes on. If the agent stepped outside the scope or touched something that belongs to others, it tells the owner right away. Questions to the owner, data, servers and the release always stay with the agent.

**Designer and developer** — Claude or Codex: the owner picks the first together with the type, and the second before the DoR, on the agent's recommendation. The designer compares solutions and writes the stories and the plan; the developer writes the code and the tests. The agent gives the other model its assignment without the owner's real data and reviews each step before accepting it: reads the changes, runs the tests, checks them against the plan and the Process, and sends back whatever it does not accept, with comments. Before calling Codex, read “Codex” in the reference: it opens the screens itself.

**Roles** from AGENTS.md are performed by separate subagents that neither designed nor wrote this work. They receive the version, the requirements and the evidence, and in a repeat review also the previous blockers and the changes, but not the conversation history; they do not talk to the owner and do not start subagents of their own. No more than three subagents work at the same time, counting Codex.

- Product Owner and CTO — in every round.
- Design Director — if a screen or user-facing text changes.
- Chief Administrator — if the placement, network, startup or data of a service changes, and in every Rollout.
- CyberSec — in every Challenge; before the DoR, if access, secrets, personal data, external entry points or a risk from RISKS.md are affected; in Closure, if something changed after the DoD or a risk is still unverified.
- Curator — if a shared Platform file changes.

The agent checks the area of any role that was not called and says so in the DoR.

**The reasoning level and the model** are chosen by the owner. The agent recommends a level at the start and at every change of phase, and for reviews also a model; without an answer it continues at the current one; approving the DoR or the DoD also confirms the “Next” line. Subagents run no higher than the chosen level. The model or the level must not be changed without consent.

## Role reviews

The Pre-Challenge reviews the design and the plan, the Challenge reviews the finished version. Order: Design Director → CTO → Chief Administrator → CyberSec → Product Owner.

**Rounds** — two to four: Claude reviews in the 1st and 3rd, Codex in the 2nd and 4th.

- Rounds 1 and 2 are full, even if the first one came out clean. Rounds 3 and 4 cover the previous blockers and whatever changed.
- All roles finish their review, and only then does the author fix things: the designer fixes the design, the developer fixes the code. A role judges only its own area and does not fix anything itself. After a code fix the agent repeats the Delivery checks and puts the corrected version on Dev.
- The review is passed when both models have reviewed and the last round has no blockers. If blockers remain after the fourth, see the reference, “After the limit”; if the second model is unavailable, see “Codex”.

**Verdict** — up to 20 lines: `version; PASS/FAIL; criterion → what the role saw and where; blockers`. A blocker is a violation that makes the result or the decision wrong: what is violated, what harm it does, what to fix. A minor issue is fixed after the round and confirmed by the same role; it does not need a new round. Only the same role can lift a FAIL, including on the other model. With a FAIL from CyberSec there is no DoR, no positive DoD and no Rollout, and that FAIL cannot be accepted. The Product Owner goes last, collects the blockers into one list without changing their meaning and checks that each one belongs to this work and this phase; anything disputed is decided by the role that raised it.

**Evidence** is what the owner will see, on the real service; for the web, in a browser, at desktop and phone size. A command's status or a stub is not evidence. If a role cannot open the result, the agent passes it the evidence. Verdicts and screenshots do not go into Git.

## 1. Discovery — understand and design

1. **Understand.** Read the project documents, the code and the data the work touches. Ask the owner about everything without which the result cannot be described.
2. **Stories.** Tie every request to a story in PROJECT, existing or new. The criterion is the owner's answer to “How will you know you got what you wanted?”, in the owner's words; personal data in examples is replaced with made-up data, the requirements themselves are not. New and changed stories are approved by the owner.
3. **Solution.** For a new feature or mechanism, compare up to three similar products and ready-made solutions; write our own only if nothing ready-made fits.
4. **Screen.** Show a prototype with real text and made-up data, screenshots and options on a check page in Dev; do not change the app itself; remove the page after approval. The approved prototype is part of the DoR, and the screen does not depart from it during development.
5. **Plan.** Write down what changes, where and on what device the owner will open it, what happens to the data, how we will check, release and roll back, how we will learn about a failure, which risks from RISKS.md this touches and how we will check them.

Before “DoR approved” there is only reading, documents and a prototype. A new or changed address needs the owner's consent and an entry in DEPLOYMENTS.json.

## 2. Pre-Challenge and DoR — agree on the work

A comment from the owner on the DoR is addressed with a targeted change: the affected roles review what changed, and the rounds do not start over if the stories and the scope are the same.

## 3. Delivery — build

- **Dev.** After “DoR approved” the agent updates the app on Dev without asking: NETWORK.md, “Releasing apps”. If Dev is the final destination, only a version that passed its tests is installed. If it breaks, restore the previous one immediately. Other environments do not change before the Rollout. People will notice only what is named in the DoR.
- **Data.** Checks do not delete or overwrite real data in any environment; an update changes it only as agreed in the DoR. Tests, documents, reports and Git contain only made-up data: the project has one test database that reproduces the owner's situations.
- **Code.** First reuse, simplify or delete, and only then add. A speedup is confirmed by measurement. The last step is deleting the old code.
- **Building on GitHub** — for everything we develop. The finished version is built once — after the tests and a trial run on the development machine. Fixes after a round or after the owner's comments are combined into one new build. Mac and Windows builds are rare, several changes at a time.
- **Tests** are written before the code: one per criterion and one per bug found; unnecessary ones are deleted. A failing test gets fixed; only an unneeded one may be deleted, and disabling is not allowed. All of them pass before the Challenge.

Before the Challenge the agent checks the complete build — tests, startup, integrations — and goes through the check steps from the DoR. Work does not go into the Challenge with a known defect unless the owner has decided to leave it.

## 4. Challenge and DoD — verify and sum up

What is reviewed is one fixed version (commit) on the project's Dev at its address from DEPLOYMENTS.json, not a copy and not a separate stack. Only one piece of work occupies the project's Dev at a time; a separate environment only by the owner's decision. The Product Owner personally goes through the scenarios; the Chief Administrator, if called, verifies that the address leads to this version. If a fix changes the DoR, the DoD is negative.

The owner always gets a DoD, both when the review is passed and when the rounds have run out.

- Positive — all mandatory criteria are confirmed, there are no blockers.
- A defect is a mismatch with a criterion or the prototype: it is fixed before the DoD, and only the owner can leave it in. An improvement beyond what was agreed is a proposal.
- If the code changed after the DoD, there is a new Challenge and a new DoD. The exception is the owner's comment on the result: if the scope is the same, it gets a targeted fix on the same Dev, without a new DoR or full rounds; the affected roles review it and the DoD is updated.
- Once the Rollout is allowed, the branch is merged.

## 5. Rollout — release

The same version as in the DoD is installed, without rebuilding (for GitHub, the same files), in the environment named in the DoR. If that is Dev, there is no second installation: what is already there gets checked.

1. **Before installing**, reread NETWORK.md, ARCHITECTURE.md and DEPLOYMENTS.json; installation, checks and rollback follow NETWORK.md. Compare the environment, the address, the source and what is actually on the server; a mismatch stops the release. The Chief Administrator confirms that the previous version can be restored. For Public: “Minimum leak checks” in NETWORK.md, CyberSec if anything is found, and the owner's consent to publishing personal information. For a release that may interrupt the agent itself, see the reference, “Release”.
2. **Installation.** The agent installs the version and checks it and its integrations (in Private, on the VM itself), and the Product Owner goes through the steps from the DoR. If the result appears on a schedule, the team waits for the first real one.
3. **Afterwards.** The Chief Administrator checks startup, restart, data, monitoring, resources and neighboring services. Old things on the server are deleted after the owner's “yes” to a list; previous releases of our own stack follow NETWORK.md.

The owner checks their own login personally, at the first deployment or on a new route, before closing; this does not delay the installation.

If something fails, the agent restores the previous version without asking and tells the owner. If the DoR is unchanged and rounds remain, the work goes back to Delivery and a new Challenge; otherwise the DoD is negative.

## 6. Closure — close

Starts after the Rollout; without one, if the DoR did not call for a release or the owner stopped the work. After a failure or a stop, first restore and verify the previous working version, including on Dev; do not merge the branch of stopped work — whether to keep or delete it is the owner's decision; if it has already been merged, revert its changes in a separate PR.

1. README, PROJECT, ROADMAP, NETWORK and RISKS match reality. Closed work is one linked line in PROJECT; unfinished items the owner has not answered stay.
2. The accepted result is merged and pushed to the main repository. The worktree, the branch and everything temporary are deleted, except a branch the owner decided to keep. Do not touch the worktrees and branches of open work. Leftovers of merged work are deleted if they contain no unsaved files, including ones hidden by `.gitignore` (except those a build can recreate); for unmerged ones, one line to the owner: what is inside, merge or delete.
3. An error in the process itself or a repeated violation is the “Process” line in the final report; after the owner agrees, it goes into PROCESS-ISSUES.md.

Until this is done, the work is not closed. A result that has not been accepted is not marked `[CLOSED]`.

## Reports

A message contains everything needed for a decision: the result, the limitations, where to check, what is needed from the owner; past phases and rounds are not retold. The DoR, the DoD and the closing report strictly follow the Product Owner's templates in AGENTS.md. All other messages about progress start with the line “Phase: <phase> · <what is inside>”; for an errand, “Phase: errand”.

A question to the owner goes in a question dialog, separate from status updates, with the recommended option first. If the answer requires links or text, including the DoR and the DoD, there is no dialog: the question goes in the message. Screens are shown as one link, per the template or right after the “Phase” line; the page has only what is needed for the decision, in order, with captions. Do not open screenshots in the chat: a subagent looks at the ones used during the work.

The agent does lookups, searches and commands itself. If it cannot be done without the owner, the command is a single line: on which machine, what it does, with a check of the machine name. It has been tested in advance under the same conditions, does not close the terminal and asks for root only if a narrow permission is not enough.

## Documents

Every item is written down in one place; everywhere else there is a link. Outdated text is replaced; the history is in Git. The state of the work — the phase, what is done, what is next, the round number — is one block in PROJECT, up to 10 lines. No diaries, HANDOFF, CHANGELOG, bug lists or review reports are kept; documents for future epics and empty templates are not created.

**Shared Platform files** (listed in the reference, “Documents”) change only after the owner's “yes” to a “before → after” that a curator has checked against the complete final file; approving a DoR does not replace this. The exceptions are the project's own entries in DEPLOYMENTS.json and an entry in PROCESS-ISSUES from an accepted final report. A file does not grow without separate consent.

**What to read.** The agent: AGENTS.md, this file, the project's README and ROADMAP, the design and plan of the work, PROJECT without the stories of other work. A role: the goal and scope, the stories and criteria of the work, the owner's decisions in its area; in AGENTS.md, the common part and its own; here, “Role reviews” and the current phase.

## Keeping work isolated

**Chat title:** `[STEP] Subject`; the subject is 2–5 of the owner's words and does not change. When the step changes, the “Phase” line and the title change in the same reply. How to rename: reference, “Chat title”.

Work that changes files happens in its own worktree, `.worktrees/<work>`; do not switch the branch of the shared directory. Commit only your own files, by name; do not touch other people's changes. If a project has open work of its own, only that work's chat changes the project: findings are handed over there. Change only the resources of your own work: before writing and after every change of connection, check the branch, the directory, the server and the database; if the target is unknown, read only.

After the context has been compacted, reread the Process and the state of the work in PROJECT. For projects on GitHub, see the reference, “GitHub”.

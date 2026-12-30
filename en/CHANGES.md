# What changed

The previous publication was version 4.9. Here are all the steps since 4.5 and the history of versions. Earlier texts are under the tags [v4.9](https://github.com/0xParshikov/Product-Development-Process-by-0xParshikov/tree/v4.9) and [v4.5](https://github.com/0xParshikov/Product-Development-Process-by-0xParshikov/tree/v4.5) (in Russian).

## 4.9 → 4.10 · December 30, 2026

- **Codex opens the screens itself.** Its sandbox used to keep it from starting a browser: Codex drew blind, and Claude brought it the screenshots. Now, while designing and developing, it starts the site itself, checks it at phone and desktop size and fixes it.
- **How to turn it on.** Copy the setting from [ekrany.toml](deploy/codex/ekrany.toml) into `~/.codex/config.toml` and call Codex without `-s` and `sandbox_mode`: they cancel it. Only a site that Codex itself started, in the same command as the browser, is open to it. The internet and the machine's other sites are closed. After copying, check for yourself: an outside address and a site started on the machine without Codex must not open from its sandbox.
- **The limit of the setting.** It is for Linux and closes the machine's services in `/run`. Sockets outside `/run` stay open, for example Docker Desktop in the home folder. Run Codex under an account that has no such services.
- **Build on GitHub once.** The finished version is built after the tests and a trial run, and fixes are combined into one new build. If you build every change, the monthly limit runs out quickly.

## 4.8 → 4.9 · December 23, 2026

- **The type of work, at any moment.** A request to find a cause, check, fix, update or make something counts as work, even in the middle of a conversation. The agent first names the type briefly and waits for confirmation; a small fix is only named and then done right away.
- **Updating off-the-shelf software is an errand.** Someone else's program can be updated and restarted in place without a plan or a DoR. The rollback is ready in advance, and every step is followed by a check.
- **Screens as one link.** The page has only what is needed for the decision, in order, with captions.
- **DoR and DoD without a separate dialog.** If the answer requires links or text, the question goes in the message itself.

## 4.7 → 4.8 · December 22, 2026

The main goal was to cut: the three files became a third shorter, from 6,316 to 4,301 words in Russian. The phases, the roles and the owner's approvals stayed.

- **Two models.** Two to four review rounds in turn: Claude, then Codex. The first two are full. The review is passed when both models have reviewed and the last round has no blockers. If the second model is unavailable, the owner chooses: wait, or have separate subagents of the lead model review. For a small fix the substitution is automatic.
- **Who designs and who writes the code.** It can be Claude or Codex, the owner chooses. The agent reviews each step and sends back whatever it does not accept.
- **Small fix.** The agent may restore already agreed behavior without asking, if it is easy to roll back, goes only to Dev, does not touch data, money or access, and the owner has not explicitly forbidden changes.
- **No Superpowers.** There are no skills in the process anymore.
- **Roles review the finished design.** The Product Owner and the CTO no longer take part in the design work itself.
- **Bulk data changes.** First make a copy, change one record and verify it.
- **Stopped work.** Restore the previous version, do not merge the branch, revert anything already merged in a separate PR.
- **Round limit.** If blockers remain after the fourth round, the owner decides.
- **Shared rules.** The agent now merges PRs with them, after the curator's check and the owner's approval.

## 4.6 → 4.7 · November 30, 2026

- **The agent makes technical decisions itself.** After the DoR, a question about development goes to the owner only if the stories, the scope, the result or the release change. New risks go into the DoD as one list.
- **Unfinished work does not get lost.** The agent names it in the DoD, and the owner answers: now, later or not needed. “Later” goes into the project's queue.
- **Defects are fixed before the DoD.** Only the owner can leave a defect in.
- **The agent does the full check itself,** and the roles accept the finished work against their own criteria.
- **Codex in the review.** Codex performs the fourth cycle of the Challenge; if it is unavailable, the main agent's roles do.
- **CyberSec in every Challenge.** Publishing includes a leak check.
- **Only made-up data** in tests, documents and reports: one test database per project.
- **Old code is deleted before the Challenge,** as the last step of Delivery.
- **Do not touch what is not yours.** Anything the work did not create can be deleted, stopped or restarted only after a “yes” to an exact list. The exceptions are the leftovers of merged work, the old code of this work, and updating, releasing and rolling back your own app under the process rules.
- **GitHub.** Rules appeared for projects whose main repository is a private one on GitHub: changes to `main` only through a PR, what may be stored and how to release. PRs with shared Platform files, apart from the listed exceptions, are merged by the owner after the curator's check.
- **The “act autonomously to the end” command is gone.** The release follows the answer to the DoD, closing follows the answer to the final report.

## 4.5 → 4.6 · November 27, 2026

- **Closed means saved.** Work is not closed until the result is merged and pushed to the main repository.
- **Complete cleanup.** Everything temporary that the work created is deleted: files, images, volumes, stacks and screenshots.

## All versions

| Version | Date | What changed |
| --- | --- | --- |
| 1.0 | Aug 26, 2026 | The first controlled path from idea to release |
| 2.0 | Sep 2, 2026 | Checkpoints and limits of evidence |
| 2.1 | Sep 4, 2026 | Roles and eight phases |
| 2.2 | Sep 5, 2026 | EPIC-000 and lessons learned |
| 2.3 and 2.3.1 | Sep 10, 2026 | Superpowers and independent roles |
| 2.4 | Sep 12, 2026 | Project separated from epic |
| 2.4.1 | Sep 14, 2026 | Bug tracking and four metrics |
| 2.4.2 | Sep 17, 2026 | Shared documents, a cycle limit, DoD before the release |
| 2.4.3 | Sep 19, 2026 | The main agent's responsibility, resolving disagreements between roles |
| 2.4.4 | Sep 19, 2026 | Independent architecture review |
| 3.0 | Sep 22, 2026 | Review of the complete build, mandatory simplification |
| 3.1 | Sep 28, 2026 | The standalone task |
| 4.0 | Nov 16, 2026 | Types of work instead of modes, reports in plain language, a reference for rare cases |
| 4.1 | Nov 16, 2026 | Checking files outside Git before deleting a copy |
| 4.2 | Nov 16, 2026 | Development and review in the project's one Dev |
| 4.3 | Nov 17, 2026 | Short report templates, recovery after a failed release |
| 4.4 | Nov 17, 2026 | Lower token use |
| 4.5 | Nov 21, 2026 | The team finds errors, not the owner; five roles; a task has no Pre-Challenge |
| 4.6 | Nov 27, 2026 | The result is saved in the repository, temporary things are deleted |
| 4.7 | Nov 30, 2026 | The agent makes technical decisions, unfinished work is named, rules for GitHub |
| 4.8 | Dec 22, 2026 | A third shorter, two models review in turn, no Superpowers |
| 4.9 | Dec 23, 2026 | Type of work in mid-conversation, updating off-the-shelf software in place without a DoR |
| **4.10** | **Dec 30, 2026** | **Codex opens the screens itself, build on GitHub once** |

# A production process for solo development with 2 independent models

**English** · [Русский](README.ru.md)

**Version 4.10** · December 30, 2026 · [rules](en/ENGINEERING.md) · [roles](en/AGENTS.md) · [what changed](en/CHANGES.md)

![Production process flow: Discovery, Pre-Challenge, DoR, Delivery, Challenge, DoD, Rollout, Closure, lessons learned. Claude reviews Pre-Challenge and Challenge first, then Codex, up to 4 rounds. Four points where I decide are outlined: start, DoR, DoD and lessons learned.](img/process-en.png)

Hi everyone! I'm Sergey Parshikov, and I'm in charge of developing the online bank for business clients at Alfa-Bank. I have a fairly broad background in IT: before that I worked at Sber, VK and Yandex, building corporate services and services with large numbers of users.

These days I'm hooked on AI and I've decided to publish my work on GitHub. I hope you find it useful.

This is my production process. The latest version, 4.10, is built for two models working together. Mine are Claude and Codex. But I think it's also a brilliant fit if you give the hard stuff to an expensive Western model and the routine work to a free local one.

The goal is simple: get a finished version of the product without signing off on every little thing. My first attempts at vibe coding, where you hand something to an agent and add "make no mistakes", got me nowhere. The agent kept asking for interim approvals and used me as a live tester. So I started building up an AI production process, bringing regular corporate development experience into an AI ecosystem (sorry, I still can't bring myself to say the word "harness", and I still don't know if I'm using it right).

I'll admit this isn't the cheapest flow, but my time costs more. I'm ready to pay for a couple of extra rounds to get a finished version.

I dropped skills like Superpowers completely. Anthropic says so itself [in the Fable 5 guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/prompting-claude-fable-5): skills written for earlier models are often too prescriptive and can make the output worse. Models have become so good that instructions like that only hold them back. I also checked my own history: some skills never got called, others got called in the wrong places. They just burned tokens.

My process grows out of practice. It's not copied from the internet and it's not someone else's harness.

## 4 points where I step in as the customer

1. **Start.** The process helps me size up the problem:
   - **Errand** - a small self-contained job with no complex logic and no change to your own product.
   - **Task** - one story.
   - **Epic** - a group of 2-7 stories.
   - **Project** - many epics.
2. **DoR, Definition of Ready.** We agree on what the result looks like: how we'll know we got what we wanted. I made [a special template](en/AGENTS.md#product-owner) for this, and an independent Product Owner role fills it in.
3. **DoD, Definition of Done.** A report from the same Product Owner: how it turned out, what differs from the plan and what the risks are. After that I approve the release.
4. **Lessons learned.** Once it's shipped, I accept the outcome and improve the process itself.

## The core: Discovery, Delivery, Rollout

Copied straight from enterprise development.

- **Discovery.** We work out the requirements and build prototypes. Effort goes up to Extra High: everything needs thinking through.
- **Delivery.** Development. Plain High is enough here.
- **Rollout.** A mandatory phase that the community unfairly ignores. The agent has files that say what runs where and how to ship to dev and production, check it and roll it back. More on them below.
- **Closure.** We clean up loose ends: worktrees, merged branches, temporary files, old versions on the servers. We check the docs against reality. Everyone suffers from this mess.

## Digital employees (AI avatars)

A special flow that saves me from small interim approvals and checks and gets me a solid, reviewed result straight away. The agent used to make me check every little thing, and the result was still half-baked. Now my digital avatars handle acceptance:

- **CTO.** Looks online for ready-made solutions, votes against custom code and demands that things get simpler.
- **Art Director.** Meticulously compares the build with the prototype and the design system. In the rules this role is called Design Director.
- **Admin.** Makes sure none of this falls over later.
- **CyberSec.** Checks secrets, access and leaks.
- **Product Owner.** Accepts the result strictly against the user stories.

Each has [its own principles and rules](en/AGENTS.md), so take them and use them. There are fewer avatars now: 8 became 5.

## The main trick: making different models butt heads

I came up with it because the limits on my $200 Claude plan always ran out early, while I never managed to use up my ChatGPT subscription. I ended up learning how to run independent acceptance with different models. It's a powerful thing: sometimes they agree, and sometimes they don't.

1. You take, say, an epic and pick the main developer, for example Claude. It hands part of the work to Codex through GitHub.
2. Claude designs or codes and says: all done, come and accept it.
3. The avatars, run by Claude, charge into the work and give the developer hell. The developer makes a batch of fixes.
4. Same again, but now with Codex in command.
5. Blockers left? One more trip around the loop.

What I see in the end is a DoR that has been through up to 4 rounds of challenge. Same for the DoD.

## Order in the development setup

At first AI gets you all fired up and makes you feel like God. Then after a while you realize you're surrounded by tons of garbage. Disks fill up, everything is stuck in endless branches. And for someone like me, who doesn't do release engineering by hand, none of it makes any sense. So I had to put things in order.

I hope my ideas, principles and approaches help you organize your workspace too, so that your development setup looks less like a dump and more like something structured.

**Files the agent can't ship anything without**

- **NETWORK.** A map of the network and the release rules: which domain lives on which server, what's open to everyone and what's only for me, how to ship and check.
- **ARCHITECTURE.** How everything is set up and what may run where. A personal app won't end up in the public environment, however much the agent wants it to.
- **DEPLOYMENTS.** The register: what runs where and which version.

**Files that keep us from making the same mistake twice**

- **RISKS.** The risk register. A huge topic, built very tightly into the whole production process. From what I see, the people who got hooked on vibe coding have never lived in the world of real cyber threats. And 2027-28 will be the years of private data leaks. I'm a little paranoid and I take risk management seriously. Maybe even more seriously than in real life.
- **PROCESS-ISSUES.** Screw-ups in the process itself. Very handy when you're running 10 chats in parallel and realize your process is messing up. I keep asking: why didn't you do this, why did you ignore it? We log everything in a single file, and every so often I rebuild the process.

  There's a flip side. My process started at 1,500 words and then grew to 6,300. And 6,300 is too much. It didn't stick in Claude's and Codex's memory, and they started skipping steps. Now it's 4,400. All counts are for the Russian text.
- **PROJECT and ROADMAP.** Every project has its own: what we decided, what we're doing now, what comes later.

There's one rule: everything is written down in exactly one place. We replace what's outdated, and Git remembers the history.

**How it works technically**

- **Git.** Every piece of work gets its own branch and its own worktree. Claude and Codex don't trample over the same files.
- **GitHub.** I used to run my own internal Git, but I moved to GitHub. A paid plan costs next to nothing. Nothing new here for engineers. But if you've suddenly started feeling like a developer, as I have, it's very useful to see how it all works: what a merge is, what a pull request is and so on. At least you'll speak the same language as your dev team.
- **Podman.** It's like Docker. Every app sits in its own little box, a container, with everything it needs to run. If one goes down, the rest keep running. The difference: Docker usually has one main service running with admin rights, while Podman does without one, and the containers run under a regular user. If someone hacks an app, they don't get the whole server that easily.
- **3 environments, just like in enterprise.** Dev for development, Private for personal apps, Public for websites.

I won't publish the files themselves: my whole network is in there. But the rules for working with them are [in the process](en/ENGINEERING.md).

## Download it, dig in

1. Copy the files from the [`en`](en) folder to wherever your projects live.
2. Replace `<PLATFORM_ROOT>` in them with the path to the folder you copied them to.
3. In each project's `AGENTS.md`, write "Read the shared AGENTS.md and ENGINEERING.md before starting work" and give the path to them. For Claude Code, add "Read AGENTS.md before starting work" to `CLAUDE.md`.
4. The rules mention files that aren't in the folder: `NETWORK`, `ARCHITECTURE`, `DEPLOYMENTS`, `RISKS`, `PROCESS-ISSUES`, `WORKSPACES`, `SERVER-RULES`, `DESIGN_UI`, `TONE-OF-VOICE`. Write your own or remove the mentions. Every project also needs its own `PROJECT` and `ROADMAP`.

Important: this is a process for solo development. You can't just hand it to a team as is.

I work in Russian; the `en` folder is a complete English edition of the same rules.

Sergey Parshikov: [Telegram](https://t.me/OxParshikov) and [website](https://0xexqui.com/) (both in Russian) · [YouTube](https://www.youtube.com/@0xParshikov). Use and change these texts freely, with credit to the author: [CC BY 4.0](LICENSE).

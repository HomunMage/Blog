---
title:  "Orca ADE: Is Trust Really Infrastructure?"
date:   2026-12-06 11:00:00 +0800
tags: [Tech, AI]
---

# Orca ADE: Is Trust Really Infrastructure?

**Quick answer:** Orca's case for running many AI agents in parallel rests on trust. Trust should be infrastructure, not a mindset: keep bad code out of the codebase and agents will follow good patterns. If that worked, Orca's own codebase, built with Orca, should be the best proof. Its issue tracker shows the opposite: lost work, hidden failures, memory blowups, and unsafe defaults. Orca isolates problems and hides them behind a dashboard, which is the "trust as mindset" it says it replaces.

Orca is an open-source Agent Development Environment (ADE) for running many coding agents in parallel, and its co-founder is often described as "running 400 agents." This post covers what Orca claims, what "400 agents" means, what Orca's own GitHub issues show, and what real trust infrastructure for AI agents would need.

## Contents

1. What is Orca ADE?
2. What does Orca mean by "trust is infrastructure"?
3. What does "400 agents" actually mean?
4. Does Orca's own codebase pass its own test?
5. What happens when you leave Orca agents running?
6. What bugs hit Orca's core orchestration?
7. Are Orca's default permissions safe?
8. Does git worktree isolation make parallel agents trustworthy?
9. Does a clean codebase make agents write good code?
10. Is Orca's trust infrastructure or a mindset?
11. What would real trust infrastructure need?
12. What else do developers criticize about Orca?
13. How should you use Orca today?
14. FAQ

---

## What is Orca ADE?

Orca ADE is a free, MIT-licensed app from Stably AI (YC W22) for supervising several coding agents at once, each working in its own git worktree.

An IDE is designed around one person typing code. An ADE is designed around one person directing several agents, so the human moves from writing to supervising. Orca does not sell models or tokens. You bring your own subscriptions or API keys. It runs on macOS, Windows, and Linux, and can be deployed remotely and controlled from a browser or phone.

| Feature | What it does |
| --- | --- |
| One worktree per task | Each agent edits its own directory and branch, so agents don't overwrite each other's files |
| Bring your own agent | Runs Claude Code, Codex, Gemini, Grok, Cursor CLI, OpenCode, Hermes and others |
| Design Mode | Click a UI element on a web page and send its HTML, CSS, and a screenshot into the agent prompt |
| Inline diff comments | Comment on any line of a diff and send it back to the agent |
| Orchestration | A coordinator agent dispatches tasks to worker agents and sets decision gates for a human |
| Remote and mobile | Connects to remote servers over SSH and lets you review from a phone |

Before Orca, the company worked on wedding and event livestreaming, then AI testing. Session-management code from the testing product became Orca's base.

## What does Orca mean by "trust is infrastructure"?

Orca's argument is that parallel AI development depends on trust, and that trust has to come from infrastructure rather than from a developer's feeling that things are fine.

As Orca and its supporters present it, that infrastructure has three parts. (This is a paraphrase of the product's philosophy, not a verbatim Orca quote.)

1. **Isolation.** Each agent works in its own git worktree, so agents cannot overwrite each other's files.
2. **A clean codebase.** If the codebase has no bad code, agents copy the good patterns they see and produce good code.
3. **Agents checking agents.** Coordinator and reviewer agents check worker output, and humans step in at decision gates.

The principle is sound. The question is whether Orca delivers it. The claim is also testable: Orca's team builds Orca with Orca, so its own repo is the natural test case.

## What does "400 agents" actually mean?

The "400" refers to co-founder and CEO Jinjing Liang's environment. It holds more than 400 worktrees, and about 200 of them run recurring automated workflows. She is not watching 400 agents run at the same moment.

Jinjing Liang is a former senior engineer on Google Chrome and a Cornell alumna. Her co-founder is Neil Parker. In an August 2026 interview, she described her working style:

1. With parallel agents, human attention becomes the scarce resource.
2. Twenty Linear tickets become twenty parallel work streams, and progress is written back to each ticket.
3. Each workflow defines when to call a human: what starts it, what counts as done, and what should stop it.
4. When a human must decide, the agent hands over something readable, such as a one-page HTML summary of options and open questions.
5. A faster model can be cheaper overall on tasks that need several rounds of human feedback, because accepted results arrive sooner.

Her advice for newcomers is modest: start with two or three agents on independent small tasks. The app is free, but three agents in parallel use roughly three times the tokens. The "400 agents" headline is much bigger than the practice she describes.

## Does Orca's own codebase pass its own test?

If Orca's method worked, its own repo would show low regression rates, consistent architecture, predictable resource use, and a shrinking backlog. Public data shows a backlog growing faster than it is fixed.

| Snapshot | Data |
| --- | --- |
| August 2026 (third-party tracker) | 1,769 open issues vs 1,719 closed; 1,906 open PRs; more than 6 releases a day reported |
| Early December 2026 (Reddit post) | About 27,000 commits, about 6,000 open issues, more than 4,100 open PRs |
| Early December 2026 (issue tracker) | Issue and PR numbers, which share one sequence, passed 57,000 |

In August, open issues already outnumbered closed ones, so features were arriving faster than fixes. A widely upvoted December Reddit post made the obvious point: Orca says it can manage many parallel agents while keeping code quality high, yet its repo ships several updates a day, keeps adding features, and fixing one bug often seems to introduce new ones. Commenters called it agent-led sprawl: agents add code faster than humans can understand or maintain it. Thousands of unreviewed PRs mean the review step, the part that is supposed to create trust, isn't keeping up.

New bugs kept arriving on December 4 and 5, from Gmail search results showing dates without a year to Chinese HTML filenames breaking in-chat previews. One analysis noticed an issue signed "reported via Orca bot": an agent filing a bug against an agent orchestrator built largely by agents.

On Hacker News, one commenter called Orca "a total slopshow with way too many features." Another couldn't find the diff view. Features are cheap to generate with AI, but coherence and usability are not.

To be fair, bugs alone don't refute Orca's philosophy. A popular open-source project attracts many reports, duplicates, and feature requests, and issue counts don't prove AI caused the bugs. I found no systematic audit of Orca's source code. But bugs in the orchestration layer deserve extra scrutiny, because reliable orchestration is exactly what Orca sells. The next two sections cover those bugs.

## What happens when you leave Orca agents running?

Orca's pitch is that you can leave agents running unattended. Several of its own issues describe lost work, disabled goals, and agents stuck for hours.

**An update wiped every worktree (#56504, December 4, 2026).** A user left agents running overnight. In the morning Orca was open, the worktrees were there, and so were an overnight work summary and an Orca update notice. After the update restarted the app, the worktrees were gone: 12 created by Orca, plus the main clone and the coordinator's worktree, which the user had created by hand and Orca could only see. Orca runs automatic workspace cleanup a few minutes after every launch, including the restart after an update. The same user had lost a hand-made worktree days earlier and first blamed Claude, until Claude traced the deletion to Orca. A commenter named the hidden assumption: the cleanup assumes Orca is the only tool touching those files, which isn't safe.

**Users afraid to let agents run (#43428, November 2026).** A bug forwarded from Discord says the /goal feature floods the chat and, after several attempts, deletes the goal the user set. The user said they don't dare leave agents unattended because the goal feature turns itself off.

**A release crunch slowed down by Orca (#49802).** A developer ran a full day of release work through an Orca bot and wrote a field report. Several Orca behaviors slowed them enough to doubt Orca suits that use:

| Problem | Effect |
| --- | --- |
| A worker hit a transient network error | Stuck for about 15 hours with no automatic recovery |
| Codex ran out of quota | Every bot worker became unusable; Orca did not switch to another agent |
| Rules saved in the bot's MEMORY.md | Treated as reference notes, not injected instructions, so they didn't hold over long conversations |
| All workers out of quota | Work resumed only after the user told the bot to use Claude Code subagents |

The author suggested Orca use each agent's native parallelism instead of routing everything through Orca's own workers. At the critical moment, Orca's coordination layer became the bottleneck.

## What bugs hit Orca's core orchestration?

The reported bugs cluster in the properties an orchestrator exists to provide: state consistency, failure propagation, resource management, and permission boundaries. They are engineering problems, not model problems.

These are individual reports. They show the problems happened, not how many users hit them, and some were fixed in later versions.

| Category | Report | Issue |
| --- | --- | --- |
| Hidden failure | An agent failed, but the failure never reached the task state; the developer found the missing work only by inspecting the SQLite database | #8984 |
| Hidden failure | A worker's worker_done message is lost when the app briefly disconnects, so the task stays "in progress" forever | #22156 |
| Hidden failure | In 1.4.188, Orca marks a finished agent as stuck and failed, then rejects its completion report; 1.4.184 works | #16377 |
| Hidden failure | On a remote server in 1.4.261, the completion signal is rejected as an unknown task | #43618 |
| Instructions | A coordinator's mid-task correction may not reach a busy worker, which then reports done under the old instruction | #25607 |
| Dispatch | Dispatch accidentally confirms a trust prompt without delivering the intended task | #10666 |
| Dispatch | The coordinator delivers messages by writing text into the terminal input stream (PTY), which can interrupt the developer's typing and press Enter on a half-written command | #24447 |
| Dispatch | Child agents that miss a roughly 4.5-second startup poll get dropped, leaving an empty terminal | |
| Credentials | Concerns about agent configuration changes and credential handling | #9963 |
| Process lifecycle | Background processes come back after the app is closed | #18111 |
| Memory | An M4 laptop with 48 GB RAM crashes running 6 agents; app memory reaches 140 GB (closed) | #7017 |
| Memory | Memory growth, UI freezes, and crashes during parallel agent runs | #29899, #16038 |
| Memory | Linux process killed for running out of memory after about 44 hours; v1.4.264 on Mac grows until restarted | #19831, #45761 |
| Performance | Severe input latency | #6795 |
| Performance | "hello" took about 7 seconds directly in GPT and more than 30 seconds through Orca; closed as not planned | #17917 |
| Stability | Several agents producing long test output push the runtime into a crash loop | #18839 |
| Release quality | Voice dictation broke after an update because the release build stripped a loader file | #54326 |
| Platform | SSH to a Linux HPC server keeps reconnecting; Windows file watcher crashes natively | #37538, #51864 |

Other reported problems without a cited issue number: Korean IME input broken since July 2026 (Enter fails, characters dropped), the Windows terminal pane locking scroll during heavy output, the officially supported Hermes agent crashing Orca's gateway, blank cached bot entries, and keyboard focus jumping to a background browser.

The hidden failures matter most. A stuck task is visible. A failed task shown as fine, or a task that did the wrong work and shows "done," can pass review. An orchestrator that can't reliably report failure doesn't remove uncertainty. It hides uncertainty behind an abstraction. A dashboard that says "completed" is meaningless unless the state matches an outcome you can verify independently. That is a distributed-systems and state-management problem, not an AI intelligence problem.

Orca does fix quickly. Version 1.4.219 added retries for worker_done and fixed workers that could not be abandoned. New reports keep arriving after each release, though.

## Are Orca's default permissions safe?

No. By default Orca launches supported agents in "Yolo mode," adding permission-bypass flags: --dangerously-skip-permissions for Claude Code and --dangerously-bypass-approvals-and-sandbox for Codex.

Orca's rationale is that each agent works in its own worktree, so bad changes can be thrown away. A worktree isolates file versions, not execution. Agents still run as your user, with access to SSH keys, cloud tokens, .env files, the network, and every other repo on the machine. Anthropic's Claude Code documentation advises using permission-bypass modes only inside a container or VM, and a worktree is neither.

A Japanese user's first-day write-up on v1.4.217 found the same defaults plus two more: worktrees branch from origin/main, not the local branch, and Orca adds 13 hooks to the Claude Code settings file. The most dangerous configuration is the default, and users must opt out by hand.

A tool built on the idea that trust is infrastructure should make the safe setup the default. Bypassing permissions is skipping the question of trust.

## Does git worktree isolation make parallel agents trustworthy?

No. Worktrees prevent file overwrites between agents. They don't stop agents from making conflicting decisions, and they push the conflict to merge time.

| Problem | Solved by worktrees? |
| --- | --- |
| Two agents overwrite the same file at once | Yes, and git already provides this; Orca wraps it conveniently |
| Two agents change a shared data contract differently | No |
| Two agents rename or reshape the same interface | No |
| Two agents each write their own version of the same helper | No |
| An agent reads secrets or touches other repos | No, a worktree is not a sandbox |
| Knowing which agent really finished | No, see the hidden-failure bugs |
| Reviewing and merging ten branches | No, this remains the human's job |

Each branch can pass its own tests and still break the system once merged. Critics describe this as packing landmines into separate worktrees and detonating them all at merge time. An IdeaToMVP article summarizing three 2026 studies reports that 27.67% of agent PRs hit textual merge conflicts, and mixing different agents roughly doubles the conflict rate compared with a single agent.

The review work moves rather than disappears. Simon Willison and others point out that with five agents in parallel, the developer becomes a dispatcher and reviewer. If each PR needs 30 minutes of human verification, ten parallel agents produce five hours of review at once. AI code is often plausible but wrong: tests pass and lint is clean, but a hidden business rule is broken, or the tests only pass against mock data. The bottleneck has moved from writing to verifying.

Each Orca feature needs a matching piece of engineering infrastructure before it creates trust:

| Orchestration feature | Infrastructure it needs |
| --- | --- |
| Parallel agents | Verifiable task decomposition |
| Git worktrees | Enforced architectural boundaries and real sandboxing |
| Diff review | Semantic regression tests |
| Agent consensus | Executable specifications |
| Task dashboards | Reliable state machines |
| Agent permissions | Least privilege |
| Automatic retries | Bounded retries and circuit breakers |
| Agent completion reports | Independent verification |

## Does a clean codebase make agents write good code?

It helps, and bad code makes things worse. Parallel agents speed up both loops. But good examples alone don't make agents reliable, so rules need enforcement the agent can't bypass.

Agents use existing code as in-context examples, which creates a feedback loop:

- **Healthy:** good codebase → good examples in context → better AI code → stronger codebase.
- **Unhealthy:** bad codebase → polluted context → more bad code → more technical debt → more pollution.

Running more agents speeds up whichever loop you are in. If the codebase is unhealthy, adding agents amplifies the technical debt. Deleting bad code improves the context every future agent reads. Developers report the same thing: one team found that if the most-edited controller was badly written, every new controller came out badly too, whatever the rule file said.

The loop only raises probabilities, though. Developers report Claude ignoring CLAUDE.md standards for weeks, and one GitHub issue says CLAUDE.md instructions were skipped in about half of sessions. Research shows the effect is real but limited:

| Study | Finding |
| --- | --- |
| Controlled code-cleanliness experiment (arXiv 2605.20049; 6 minimal-pair repos, 33 tasks) | Cleaner code did not change whether tasks were completed. It reduced effort: about 8% fewer tokens and 34% fewer repeated file reads. Long-term effects are unknown. |
| Evaluating AGENTS.md (ETH Zurich, ICLR 2026) | Context files raised inference cost by more than 20%. LLM-generated context files mostly lowered success rates; human-written ones helped slightly. |
| AI-generated code smells (arXiv 2605.02741) | Total line count correlated strongly with architectural smells (ρ = 0.94). More detailed prompts had no statistically significant effect. |

Agents checking agents doesn't close the gap either. Different models share training data, reasoning biases, and the same repository context, so their errors aren't independent. If three agents read a codebase with a flawed authentication pattern, all three may copy it, and their agreement only shows the pattern is strong. Consensus is not correctness. Critics also describe review-induced specification erosion: when one agent works to satisfy another agent's review, the code drifts toward what the reviewer checks and away from what the business needs.

Correctness has to be checked against specifications, invariants, tests, and architecture rules that exist independently of any agent's opinion. That is where Orca's argument and Orca's practice split. A clean codebase is infrastructure only if something keeps it clean, and Orca's own backlog suggests nothing is keeping its codebase clean.

## Is Orca's trust infrastructure or a mindset?

The public evidence points to a mindset. A dashboard of tidy worktrees and green status lights makes developers feel safe handing ten agents the code at once. That feeling is the "trust as mindset" Orca says it replaces.

The argument has four steps:

1. Orca says trust must come from infrastructure: isolation, clean code, and agent review.
2. Orca is built with that method.
3. Its repo has a growing backlog, bugs in the orchestration layer, hidden failures, and permission bypass as the default.
4. So the infrastructure doesn't produce trust. It makes activity look orderly and leaves the hard part, proving that merged results are correct, to the developer.

The worktree-wipe bug (#56504) shows the mindset in code. A tool that asks you to leave agents running overnight deleted that night's work, because its cleanup assumed nothing else on the machine touched those folders. Nobody checked the assumption. Orca simply trusted it.

A polished orchestration interface makes it easy to confuse:

- activity you can see with correctness you can see;
- a task marked complete with a verified outcome;
- agents working independently with an architecture that is independent;
- code generation speed with engineering productivity;
- less supervision with more reliability;
- bypassing permissions with real trust.

A fair counterpoint: Orca is a young, fast-moving product, issue counts overstate quality problems, and the team fixes reported bugs quickly. The critique still stands on its own logic. A tool that claims to make parallel agents trustworthy should show it on its own codebase, and today it can't. Orca solves how to start many agents. How to trust many agents is still open, and an orchestration layer that doesn't enforce correctness moves the trust problem behind another layer of abstraction.

## What would real trust infrastructure need?

It needs guarantees a machine enforces, so developers don't have to trust any single agent.

| Requirement | What it means for agents |
| --- | --- |
| Architectural invariants | Rules agents can't silently break, checked by lint, types, and architecture tests |
| Executable specifications | Requirements that can be verified without asking an LLM |
| Deterministic quality gates | Checks that don't depend on a model's judgment, and that agents can't edit |
| Context hygiene | Ongoing removal of dead, duplicated, and misleading code |
| Semantic isolation | Tasks with explicit contracts and controlled dependencies |
| Reliable state | Accurate task states, atomic persistence, failures that always surface |
| Resource governance | CPU, memory, token, and time budgets per agent |
| Least privilege | Sandboxes or containers, not permission bypass |
| Independent verification | Agents never the only judge of their own output |
| Recoverability | Every failure observable, reversible, and recoverable |

Mature systems such as Kubernetes and Temporal treat resource limits, failure detection, state persistence, cancellation, and recovery as core features. Google's SRE practices and the DORA metrics offer a ready-made way to measure it.

If Orca wants to show that massively parallel AI development is sustainable, it could publish engineering metrics for its own development:

| Vanity metric | Meaningful metric |
| --- | --- |
| Concurrent agents | Verified task completion rate |
| Commits generated | Defect-adjusted development velocity |
| PRs merged | Regression rate |
| Lines of code | Maintainability and complexity |
| Features shipped | Reliability of existing features |
| Less human intervention | Independent verification coverage |
| Development speed | Long-term maintenance cost |
| GitHub stars | Production stability |

Three questions to test any tool in this category:

1. If I close and reopen the app, are in-progress tasks still there?
2. If an agent dies, how soon do I find out?
3. When it says "done," what evidence comes with it?

## What else do developers criticize about Orca?

Beyond bugs, developers say Orca is too heavy, and some question whether parallel agents can be a product at all.

- **Too heavy.** The most common Reddit complaint is that Orca packs too many features into one Electron window. Even fans say it sometimes feels sluggish.
- **Marketing vs reality.** Testimonials on Orca's site are overwhelmingly positive, while independent reviews mention UI clutter, high resource use, and sessions closed by accident.
- **YC skepticism.** One Hacker News commenter said YC-backed tools tend to degrade within weeks and recommended mature software.
- **A feature, not a product.** The strongest argument against standalone ADEs is that parallel agents are a feature. Cursor already runs background agents. If VS Code shipped a parallel-worktree extension tomorrow, Orca could be left as a decent open-source project without a business model.

Orca does have real strengths. Worktree isolation solves basic file-overwrite conflicts, CLI orchestration and remote monitoring are useful, and a free MIT tool that uses your existing subscriptions is attractive.

## How should you use Orca today?

Treat Orca as a convenient launcher for a few agents, and treat every "done" as a claim to verify.

1. Turn off the default permission bypass, or run agents inside a container or VM.
2. Update to the latest version, and check whether a bug you hit is already fixed.
3. Run two or three agents at once to start.
4. Restart long sessions periodically and watch memory.
5. Read the diff and run tests yourself instead of trusting the "done" status.
6. Before starting, confirm the worktree base commit and the hooks Orca added to your agent settings.
7. Keep worktrees you created by hand outside Orca's workspace, and commit or push work before any update or restart.
8. Plan for quota limits: know which other agent you'll switch to, because Orca won't switch for you.
9. Don't type in a terminal while the coordinator may be sending messages to it.
10. If the coordinator waits forever, read the worker's terminal directly. It may have finished long ago.
11. Move rules that matter into lint, tests, and CI, and stop agents from editing those checks.

Similar tools include Conductor, Superset, cmux, Herdr, T3 Code, and Paseo. I haven't reviewed their issue trackers, so I can't say whether switching would be more stable.

---

## FAQ

**Is Orca ADE free?**
Yes. Orca is open source under the MIT license. You pay for the agents you plug in, such as Claude Code or Codex subscriptions, and three agents in parallel use roughly three times the tokens.

**Does Orca really run 400 agents at once?**
No. Co-founder Jinjing Liang keeps more than 400 worktrees, and about 200 of them run scheduled automated workflows. She is not watching 400 agents at the same time.

**What does "trust is infrastructure" mean for AI agents?**
It means trust should come from machine-enforced guarantees such as isolation, tests, and reliable state, not from a feeling that the agents are doing fine. Orca promotes the idea, but its own bugs and backlog suggest its implementation doesn't meet it yet.

**Is a git worktree a sandbox?**
No. A worktree separates file versions so agents don't overwrite each other. Agents still run as your user with access to your keys, tokens, network, and other repos, so permission-bypass modes need a container or VM.

**Is Orca stable enough for production work?**
GitHub issues show an update wiping worktrees, hidden task failures, terminal input injection, memory growth, and crash loops across several versions, and some are fixed. Keep agent count low, turn off the permission bypass, and verify every result with diffs and tests.

---

## Resources

**Orca and Stably AI**

- Orca on GitHub: https://github.com/stablyai/orca
- Issues: https://github.com/stablyai/orca/issues
- Pull requests: https://github.com/stablyai/orca/pulls
- Discussions: https://github.com/stablyai/orca/discussions
- v1.4.219 release notes: https://github.com/stablyai/orca/releases/tag/v1.4.219
- Y Combinator, Stably AI (Orca): https://www.ycombinator.com/companies/stably-ai-orca/jobs
- When 400 AI Agents Need One Human (interview write-up by Yuzheng Sun): https://yuzheng.substack.com/p/when-twenty-ai-agents-need-one-human
- Orca Explained (DEV): https://dev.to/arshtechpro/orca-explained-the-agent-development-environment-for-running-ai-coding-agents-in-parallel-440n
- Orca hands-on review by Ramón Chancay (DEV): https://dev.to/devrchancay/orca-the-ade-for-orchestrating-a-fleet-of-coding-agents-in-parallel-2jhe
- First-day pitfalls (Japanese, note): https://note.com/nice_moraea8655/n/n1e0408aadca3?hl=en

**Orca issues cited**

- Work loss and unattended runs: #56504 https://github.com/stablyai/orca/issues/56504 ; #43428 https://github.com/stablyai/orca/issues/43428 ; #49802 https://github.com/stablyai/orca/issues/49802
- Hidden failures and dispatch: #8984 https://github.com/stablyai/orca/issues/8984 ; #22156 https://github.com/stablyai/orca/issues/22156 ; #16377 https://github.com/stablyai/orca/issues/16377 ; #43618 https://github.com/stablyai/orca/issues/43618 ; #25607 https://github.com/stablyai/orca/issues/25607 ; #10666 https://github.com/stablyai/orca/issues/10666 ; #24447 https://github.com/stablyai/orca/issues/24447 ; #9963 https://github.com/stablyai/orca/issues/9963 ; #18111 https://github.com/stablyai/orca/issues/18111
- Memory and performance: #7017 https://github.com/stablyai/orca/issues/7017 ; #29899 https://github.com/stablyai/orca/issues/29899 ; #16038 https://github.com/stablyai/orca/issues/16038 ; #19831 https://github.com/stablyai/orca/issues/19831 ; #45761 https://github.com/stablyai/orca/issues/45761 ; #6795 https://github.com/stablyai/orca/issues/6795 ; #17917 https://github.com/stablyai/orca/issues/17917 ; #18839 https://github.com/stablyai/orca/issues/18839
- Release and platform: #54326 https://github.com/stablyai/orca/issues/54326 ; #57642 https://github.com/stablyai/orca/issues/57642 ; #37538 https://github.com/stablyai/orca/issues/37538 ; #51864 https://github.com/stablyai/orca/issues/51864

**Reviews, analysis, and discussion**

- Issues and Feedbacks (zread.ai): https://zread.ai/stablyai/orca/6-issues-and-feedbacks
- Two Ways to Fan Out Five Coding Agents (IdeaToMVP): https://ideatomvp.ai/en/blog/parallel-coding-agents-merge-conflict-rate-founders-2026
- Orca Review 2026 (Vibe Coding Hub): https://vibecodinghub.org/blog/orca-review
- Orca Built an IDE for Agent Fleets. Is the ADE Real? (AgentConn): https://agentconn.com/blog/orca-ade-agent-fleet-parallel-coding-agents-2026/
- Orca and the Rise of the ADE (Substack): https://rickhigh.substack.com/p/orca-and-the-rise-of-the-agent-development
- Orca vs Herdr vs T3 Code vs Paseo (OpenChamber): https://openchamber.dev/blog/orca-vs-herdr-vs-t3-code-vs-paseo/
- Hacker News: https://news.ycombinator.com/item?id=50236557 ; https://news.ycombinator.com/item?id=49234708 ; https://news.ycombinator.com/item?id=49614141

**Clean code and agent rules**

- HN, Clean code in the age of coding agents: https://news.ycombinator.com/item?id=47704285
- DEV, Your Agent Is Only as Good as Your Codebase: https://dev.to/harundotdev/your-agent-is-only-as-good-as-your-codebase-5h0j
- Claude Code issues on ignored CLAUDE.md: https://github.com/anthropics/claude-code/issues/17530 ; https://github.com/anthropics/claude-code/issues/21119
- Code cleanliness experiment (arXiv 2605.20049): https://arxiv.org/pdf/2605.20049
- Evaluating AGENTS.md (arXiv 2602.11988): https://arxiv.org/html/2602.11988
- AI-generated smells (arXiv 2605.02741): https://arxiv.org/html/2605.02741v1

**Security and engineering principles**

- Claude Code security docs: https://docs.anthropic.com/en/docs/claude-code/security
- OpenAI Codex CLI: https://github.com/openai/codex
- Google SRE Book, Monitoring Distributed Systems: https://sre.google/sre-book/monitoring-distributed-systems/
- Google Engineering Practices, Code Review: https://google.github.io/eng-practices/review/
- Martin Fowler, Technical Debt: https://martinfowler.com/bliki/TechnicalDebt.html
- DORA metrics: https://dora.dev/guides/dora-metrics-four-keys/

This post is a technical critique, not a source-code audit of Orca. It draws on GitHub issues, Reddit and Hacker News discussions, and third-party reviews from July to December 2026. Issue reports are user reports, not independently reproduced findings, and some are already fixed. Repository counts come from different dates and sources and change daily. Bugs in Orca don't by themselves prove that parallel AI development caused them.

---

## SEO Settings

| Field | Content |
| --- | --- |
| Title | Orca ADE Review: Is "Trust Is Infrastructure" True? |
| Meta description | Orca ADE says trust in parallel AI agents is infrastructure. Its own issues show lost work, hidden failures, and Yolo-mode defaults. |
| Slug | orca-ade-trust-infrastructure |
| Search intent | Evaluative; the reader is deciding whether to trust Orca and parallel coding agents |
| Core keywords | Orca ADE, Orca ADE review, parallel AI coding agents, agent development environment |
| Long-tail questions | Is Orca ADE stable; does Orca run 400 agents; is git worktree a sandbox; does clean code make AI agents follow patterns; Orca ADE bugs; Orca yolo mode |
| Semantic terms | git worktree, Stably AI, Jinjing Liang, Claude Code, Codex, coordinator agent, worker_done, dangerously-skip-permissions, AGENTS.md, CI enforcement, AI slop, DORA metrics |
| Image ALT | 1. Orca ADE trust claim: isolation, clean code, agent review; 2. What git worktree isolation does and doesn't solve; 3. Vanity metrics vs meaningful engineering metrics for AI agents |
| Internal links | Related post on Claude Code workflows, anchor text "Claude Code auto-editing"; related post on AI tooling, anchor text "AI coding agents" |

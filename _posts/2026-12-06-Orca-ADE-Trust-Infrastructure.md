---
title:  "Orca ADE: Is Trust Really Infrastructure?"
date:   2026-12-06 11:00:00 +0800
tags: [Tech, AI]
---

Orca's whole pitch for running a fleet of AI agents in parallel comes down to one word: trust. And their take on trust sounds great. Trust isn't a mindset, it's infrastructure. Give every agent its own git worktree, keep bad code out of the codebase, let agents review each other, and the AI will follow your good patterns and write good code.

I actually agree with the principle. My problem is with Orca.

If that method works, Orca's own codebase should be the best proof. The Orca team builds Orca with Orca. So go look at their repo. What you find there is the opposite of trust.

## First, what Orca is

Orca ADE is a free, MIT-licensed "Agent Development Environment" from Stably AI, a YC W22 startup. You plug in your own Claude Code, Codex, Gemini, or whatever, and Orca gives each task its own git worktree so agents don't overwrite each other's files. There's a coordinator agent that hands out work to worker agents, inline diff comments, a mobile app, remote servers over SSH. Nice features, honestly.

You've probably heard the headline "the founder runs 400 agents." What co-founder Jinjing Liang actually described in an August 2026 interview is more than 400 worktrees, about 200 of them running scheduled automations. She's not watching 400 agents at once. Her actual advice to newcomers is pretty modest: start with two or three agents on independent tasks. Fine. But the headline sells something much bigger.

## Now look at their repo

In August 2026, a third-party tracker had Orca at 1,769 open issues vs 1,719 closed, 1,906 open PRs, and more than six releases a day. Open issues outnumbered closed ones. Features were coming in faster than fixes.

By early December, a heavily upvoted Reddit post counted about 27,000 commits, about 6,000 open issues, and more than 4,100 open PRs. Issue and PR numbers had passed 57,000. People called it agent-led sprawl: agents adding code faster than any human can understand or maintain it. Thousands of PRs nobody reviewed means the review step, the very thing that's supposed to create trust, has fallen behind.

My favorite detail: someone spotted an issue signed "reported via Orca bot." An agent filing a bug against an agent orchestrator built mostly by agents. On Hacker News one commenter just called Orca "a total slopshow with way too many features."

OK, to be fair, issue counts alone don't prove much. Popular projects get flooded with duplicates and feature requests, and nobody has done a real audit of Orca's source. So let's look at what the bugs actually are. That's where it gets bad, because they're in exactly the part Orca is selling: orchestration.

## It deleted a whole night of work

Issue #56504, December 4, 2026. A user lets agents run overnight. In the morning Orca's open, the worktrees are there, there's a nice overnight summary, and there's an update notice. They update, Orca restarts, and every worktree is gone. Twelve that Orca made, plus the main clone and the coordinator's worktree that the user had made by hand.

Why? Orca runs an automatic workspace cleanup a few minutes after every launch, including the restart after an update. The same user had lost a hand-made worktree days earlier and blamed Claude, until Claude traced it back to Orca. A commenter nailed it: the cleanup assumes Orca is the only tool touching those files.

Think about that. A tool that tells you "go ahead, leave your agents running overnight" wiped out that night's work, because of an assumption nobody checked. That's trust as a mindset, written in code.

## Users are scared to let go

In #43428, a user says the /goal feature spams the chat and then deletes the goal they set. Their words, basically: I don't dare leave the agents alone, because the goal feature turns itself off. For a product whose whole selling point is "let go," that's brutal.

Then there's #49802, a long field report from someone who ran a full release day through an Orca bot. A worker hit a temporary network error and sat stuck for about 15 hours with no recovery. When Codex ran out of quota, every bot worker died and Orca didn't switch to another agent. Rules saved in the bot's MEMORY.md were treated as reference notes, so they didn't hold in long conversations. Work only resumed when the user told the bot to use Claude Code's own subagents. The author's conclusion: Orca should just use each agent's native parallelism instead of routing everything through its own workers. The coordination layer became the bottleneck right when it mattered.

## And the orchestration bugs keep coming

Here's a sample. These are individual reports and some are fixed, but look at where they cluster:

- #8984: an agent failed, the task never showed the failure, and the developer only found the missing work by digging into the SQLite database.
- #22156, #16377, #43618: finished agents whose "done" signal got lost, or who got marked failed, or whose completion was rejected as an unknown task.
- #25607: the coordinator corrects an instruction mid-task, the busy worker never gets it, and reports "done" on the old instruction.
- #10666: dispatch clicks through a trust prompt but never actually delivers the task.
- #24447: the coordinator sends messages by typing straight into the terminal input stream, so it can interrupt you mid-typing and hit Enter on your half-written command.
- #7017: 48 GB M4 MacBook, six agents, app memory hits 140 GB, crash. Plus #29899, #16038, #19831, and #45761 for memory growth, freezes, and an out-of-memory kill after about 44 hours.
- #17917: "hello" takes about 7 seconds in GPT directly and 30+ seconds through Orca, which just shows "working." Closed as not planned.
- #54326: a release build stripped a loader file and broke voice dictation.

The scariest category is hidden failure. A stuck task you can see. A failed task that looks fine, or wrong work marked "done," walks right past review. An orchestrator that can't reliably tell you when something failed doesn't remove uncertainty. It hides it behind a dashboard. And none of this is an AI intelligence problem. It's plain old state management and distributed systems.

## The defaults skip trust entirely

By default Orca launches agents in "Yolo mode": --dangerously-skip-permissions for Claude Code, --dangerously-bypass-approvals-and-sandbox for Codex. Their reasoning: each agent is in its own worktree, so you can throw away bad changes.

But a worktree isn't a sandbox. It separates file versions, not execution. The agent still runs as you, with your SSH keys, cloud tokens, .env files, network, and every other repo on your machine. Anthropic's own docs say to use permission bypass only inside a container or VM. A worktree is neither.

A Japanese user's first-day write-up found the same thing, plus worktrees branching from origin/main instead of your local branch, and 13 Orca hooks added to the Claude Code settings. If trust is infrastructure, the safe setup should be the default. Bypassing permissions just skips the trust question.

## Worktrees hide the conflict until merge day

Worktrees do one thing well: two agents can't overwrite the same file. Git already gave us that. Orca wraps it nicely.

What worktrees can't stop: two agents changing the same data contract in different ways, renaming the same interface, each writing their own copy of the same helper. Every branch passes its own tests, and then it all blows up when you merge. One critic called it packing landmines into separate worktrees and setting them all off at merge time. An IdeaToMVP write-up of three 2026 studies says 27.67% of agent PRs hit textual merge conflicts, and mixing different agents roughly doubles that.

And the review work doesn't disappear, it moves to you. If each PR takes 30 minutes to verify, ten parallel agents dump five hours of review on you at once. AI code is often plausible but wrong: green tests, clean lint, a business rule quietly broken, or tests that only pass against mocks.

## About "good code makes AI write good code"

I believe this part. Agents copy what they see. Clean codebase, good examples in context, better code, cleaner codebase. Messy codebase, polluted context, more mess. And running more agents speeds up whichever loop you're in.

But it's a tendency, not a guarantee. People report Claude ignoring CLAUDE.md for weeks. One controlled experiment found cleaner code didn't change whether tasks got done, it just cut tokens about 8% and repeated file reads 34%. Agents reviewing agents doesn't fix it either: models share training data and blind spots, so three agents reading a bad auth pattern may all copy it. Agreement isn't correctness. And when one agent writes to please another agent's review, the code drifts toward what the reviewer checks and away from what you actually need.

So a clean codebase only counts as infrastructure if something keeps it clean: lint, type checks, architecture tests, CI the agent can't edit. Orca's own backlog says nothing is doing that for Orca.

## So is it infrastructure or a mindset?

Here's my whole argument in four steps. Orca says trust comes from isolation, clean code, and agent review. Orca is built that way. Orca's repo has a growing backlog, orchestration bugs, hidden failures, and permission bypass by default. So that setup doesn't produce trust. It makes activity look orderly and leaves the hardest part, proving the merged result is correct, to you.

A tidy dashboard of worktrees and green lights makes you feel safe handing ten agents your code. That feeling is exactly the "trust as mindset" Orca says it replaces. Seeing activity isn't seeing correctness. "Completed" isn't verified. Less supervision isn't more reliability.

Is Orca useless? No. Worktree isolation is real, remote monitoring is handy, and it's free and uses your existing subscriptions. It's a young product moving fast, and they fix bugs quickly. Version 1.4.219 fixed lost done-signals, for example. Orca solved "how do I start a lot of agents at once." "How do I trust a lot of agents at once" is still open.

If Orca really wants to prove massively parallel AI development works, I'd love to see them publish real numbers for their own repo: regression rate, verified task completion rate, how stable existing features stay. Not agent count, commit count, or stars.

## If you still want to use it

I'd treat Orca as a handy launcher for two or three agents and nothing more. Turn off the Yolo default or run agents in a container. Keep your hand-made worktrees outside Orca's workspace, and push before any update. Don't trust "done," read the diff and run the tests yourself. Know which agent you'll switch to when quota runs out, because Orca won't. And put your important rules in lint and CI, somewhere the agents can't touch.

---

**Sources**

- Orca on GitHub: https://github.com/stablyai/orca
- Issues cited: #56504, #43428, #49802, #8984, #22156, #16377, #43618, #25607, #10666, #24447, #7017, #29899, #16038, #19831, #45761, #17917, #54326, at https://github.com/stablyai/orca/issues
- When 400 AI Agents Need One Human (Yuzheng Sun): https://yuzheng.substack.com/p/when-twenty-ai-agents-need-one-human
- First-day pitfalls (Japanese, note): https://note.com/nice_moraea8655/n/n1e0408aadca3?hl=en
- Two Ways to Fan Out Five Coding Agents (IdeaToMVP): https://ideatomvp.ai/en/blog/parallel-coding-agents-merge-conflict-rate-founders-2026
- Issues and Feedbacks (zread.ai): https://zread.ai/stablyai/orca/6-issues-and-feedbacks
- Hacker News: https://news.ycombinator.com/item?id=50236557 ; https://news.ycombinator.com/item?id=49614141
- Code cleanliness experiment (arXiv 2605.20049): https://arxiv.org/pdf/2605.20049
- Claude Code security docs: https://docs.anthropic.com/en/docs/claude-code/security

Issue reports are user reports, not reproduced findings, and some are fixed. Repo numbers come from different dates and change daily.

---

## SEO Settings

| Field | Content |
| --- | --- |
| Title | Orca ADE: Is Trust Really Infrastructure? |
| Meta description | Orca ADE says trust in parallel AI agents is infrastructure. Its own repo shows lost work, hidden failures, and Yolo-mode defaults. |
| Slug | orca-ade-trust-infrastructure |
| Core keywords | Orca ADE, Orca ADE review, parallel AI coding agents, git worktree agents |
| Internal links | RSI post, anchor text "recursive self-improvement" |

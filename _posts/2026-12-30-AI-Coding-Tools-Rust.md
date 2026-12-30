---
title:  "Did Codex, Copilot, and Claude All Move to Rust?"
date:   2026-12-30 14:00:00 +0800
tags: [Tech, AI]
---

Lately I keep seeing "all the AI coding tools are moving to Rust."

Short answer: kind of, but not really. Codex did. Copilot did. Claude is the interesting one, because Anthropic moved its API to Rust but left Claude Code itself in TypeScript.

Here's how each one actually played out.

**Codex went first.** Back in May 2025, OpenAI said Codex CLI was "going native" and rewrote it from TypeScript to Rust. The reasons were pretty practical: no more Node.js needed to install it, no garbage collector eating memory, and tighter sandboxing on Linux. Today the engine is Rust, and the TypeScript is basically a thin npm wrapper and SDK. Their release tags are literally named `rust-v0.17x`.

**Copilot went all in.** In September 2026, GitHub published how they moved the Copilot agent runtime, the shared engine behind the CLI, the app, and the SDK, from TypeScript to Rust. Around 800,000 lines of Rust. About 14.5 weeks. Mostly written by AI agents, with roughly one engineer reviewing. Reported token cost: around $120K.

The numbers they reported are wild. Under one concurrent workload it ran about 15.9 times faster. Memory for a 10-client batch went from 1,383 MB to 126 MB. Single-turn startup dropped from about 5 seconds to under 300 ms. And because it's Rust, other products can embed it directly through a C ABI instead of spawning a Node process.

But here's the part I like most: it compiled, the tests passed, and they still found dozens of business-logic regressions. The compiler can tell you the memory is safe. It can't tell you the behavior is the same.

GitHub's Stephen Toub was careful to say this isn't a claim that every big TypeScript program should become Rust. They needed embedding, low startup cost, and predictable resource use. Rust fit that.

**Claude is where it gets confusing.** Three different things happened, and people mash them together.

First, Anthropic moved the Messages API, the thing that serves every Claude request, from Python to Rust. They report about 70% less CPU per request, more than 80% less memory, and about 20% lower median time-to-first-token on Claude Code traffic.

The writing part was fast. Claude reportedly wrote the core Rust request path in about a week. The verifying part took months. They ran real production traffic through both the Python and Rust versions side by side and compared the outputs. When they started, it passed 700 integration tests but only matched real behavior 24% of the time. They got that to 99.6% before switching traffic over.

Second, Bun, the JavaScript runtime Claude Code runs on, was rewritten from Zig to Rust, using Claude Code. About a million lines in under two weeks, the test suite passed, and then 19 regressions showed up after merging and got fixed. Claude Code started shipping on the Rust Bun around v2.1.181 in June 2026.

Third, and this is the twist: Claude Code itself is still TypeScript. Instead of rewriting it, the Bun team built ahead-of-time compilation, so the TypeScript gets compiled straight into native machine code. They report around 40% less memory, 40% less CPU, and 20% faster startup. As far as I can tell it's still an opt-in preview.

Jarred Sumner basically said it like this: instead of making you rewrite in Rust, we rewrote the JavaScript compiler to output native code.

So for Claude, the infrastructure moved to Rust, the runtime underneath moved to Rust, and the app on top stayed TypeScript.

**So why now?**

I think it's three things.

AI removed Rust's biggest barrier. People avoided Rust because it's slow to write and the borrow checker hurts. When an agent writes most of the code, that pain mostly disappears. GitHub said borrow-checker errors were only 1.7% of the compile errors their agents hit.

Agent tools also hit Node's weak spots. They run for hours, spawn tons of subprocesses, keep lots of sessions open, and start up constantly. Startup time and memory stop being minor details. Anthropic's API traffic reportedly grew something like 1,800x in two years. At that scale, Python and V8 overhead becomes real money.

And the hard part moved. Writing a million lines of Rust is cheap now. Proving it behaves exactly like the old code is expensive. Anthropic spent about a week writing and five months verifying. GitHub shipped in small steps with automated checks instead of one big switch. Both still found bugs after the tests went green.

The bigger thing I notice: this is AI rewriting the stack AI runs on. Copilot used Copilot to rewrite Copilot's runtime. Claude Code rewrote the runtime Claude Code sits on. It's the same pattern I wrote about in my RSI post, AI working its way down the stack, one layer at a time.

So no, nobody stopped writing TypeScript or Python. The new normal looks more like this: build the product fast in whatever language is comfortable, then let AI rewrite the hot, heavy core in Rust once it's worth it. And if you can get native speed without a rewrite, like Claude Code did, that works too.

---

**Sources**

- OpenAI, Codex CLI is Going Native (May 30, 2025): https://github.com/openai/codex/discussions/1174
- GitHub, Migrating the GitHub Copilot runtime to Rust, using Copilot (Sep 16, 2026): https://blog.github.com/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/
- Anthropic, How Anthropic runs large-scale code migrations with Claude Code (Jul 16, 2026): https://claude.com/resources/articles/ai-code-migration
- The New Stack, Anthropic found a way to speed up Claude Code without a Rust rewrite: https://thenewstack.io/claude-code-bun-aot/
- Simon Willison, Rewriting Bun in Rust: https://simonwillison.net/2026/Jul/8/rewriting-bun-in-rust/
- DevClass, OpenAI rewrites AI coding tool in Rust: https://www.devclass.com/ai-ml/2025/06/02/nodejs-frustrating-and-inefficient-openai-rewrites-ai-coding-tool-in-rust/1619589
- Also: Anthropic, Migrating our Messages API to Rust; The Register, Microsoft agentically ports Copilot runtime to Rust for $120K; Dataconomy on the 70% CPU cut

Numbers are as reported in these posts and coverage. Some details, like dates and version numbers, differ a bit between sources.

---

## SEO Settings

| Field | Content |
| --- | --- |
| Title | Did Codex, Copilot, and Claude All Move to Rust? |
| Meta description | Codex CLI and the Copilot runtime moved to Rust. Anthropic moved its Messages API and Bun to Rust, but Claude Code stayed TypeScript with AOT compilation. |
| Slug | codex-copilot-claude-rust-migration |
| Core keywords | Codex Rust, Copilot Rust rewrite, Claude Code Rust, Bun Rust, AI code migration |
| Internal links | RSI post, anchor text "AI working its way down the stack" |

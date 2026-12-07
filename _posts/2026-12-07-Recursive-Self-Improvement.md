---
title:  "The AI Industry Is Already on the RSI Path"
date:   2026-12-07 10:00:00 +0800
tags: [Tech, AI]
---


I think the AI industry is already doing recursive self-improvement. Not someday. Now.

When people say RSI, they usually picture the movie version: one AI locked in a server room, rewriting its own code overnight until it wakes up as a god. That's why the debate keeps going in circles. Musk says we've already entered RSI. Altman says we need limits on it. Scale Labs builds a 45-task "RSI Bench" and concludes it isn't here yet. They can all be right, because they're looking at different things.

Stop looking for one model improving itself. Look at the whole industry. AI helps engineers build AI. The better AI helps build the next one. That loop is already spinning, and humans are still in it, just stepping in less and less often.

## It started with GPT-3, honestly

Think about it. The moment engineers started using GPT-3 to write code, AI was helping build software, and AI is software. That's the prototype loop right there.

Then Copilot moved AI into the editor. You type, it finishes the line. Then Claude got good at coding and went from "finish this line" to "read this whole repo and build the feature." Then agentic CLIs: the AI reads files, edits code, runs tests, reads the errors, fixes them, and tries again. You check in after half an hour, or after lunch.

The thing that's growing exponentially is how long you can let go, more than benchmark scores. With GPT-3 you checked every snippet. With Copilot, every few seconds. With Claude Code, you hand over a task, make coffee, and come back to review. METR measures exactly this, the length of task AI can finish on its own measured in human time, and it keeps doubling every several months.

Claude wasn't the first coding model, but Anthropic was one of the first labs to push a strong coding model into agentic engineering. That's the real turning point. The agent's loop of try, test, read the error, and fix is the same loop as AI research: hypothesis, implementation, experiment, analysis, revision. So coding agents getting better doesn't stay downstream. It flows straight back into how AI gets made.

## Why coding broke first

Coding has a built-in judge. A test passes or fails. The compiler accepts your code or yells at you. An agent can hit a wall, read the error, and fix it without waiting for a human to grade it.

And AI is made of code. Get good at code and you're automatically good at helping build the next AI. That's where the loop clicks shut.

## The part I care about more: AI is going down the stack

Speed is one thing. Depth is the bigger thing.

Early on, AI wrote apps: Python scripts, web pages, API glue. Stuff with tons of examples online. Now it's writing compilers, distributed training schedulers, inference engines, CUDA and Triton kernels. That's a different league.

The deeper the layer, the bigger the payoff. Write a good app and one product benefits. Write a good library and lots of products benefit. Write a faster GPU kernel and every model trained or run on it benefits, including the next AI that's helping write kernels. Improve the training algorithm and the next model gets smarter and cheaper. Improve chip design and future compute supply goes up.

This isn't hypothetical. Google DeepMind's AlphaEvolve (2025) found improvements that went into data center scheduling, TPU circuit design, and kernels used in AI training. AI polishing the machine that feeds it.

Low-level work also suits AI surprisingly well, for the same reason coding did: the targets are measurable. Faster or not, less memory or not, correct numbers or not. The profiler tells you latency, bandwidth, occupancy. A human engineer tries ten versions and gets tired. An agent tries thousands overnight and doesn't complain about CUDA error messages.

There's one more thing that gets me. Human engineering is split by layer. A frontend dev doesn't know compilers. A compiler expert doesn't know chip physics. An ML researcher usually doesn't know GPU microarchitecture. Everyone optimizes inside their own box. An AI that understands model architecture, kernels, compilers, and distributed systems all at once can optimize across the boxes. AI is moving from using the stack, to building it, and maybe to designing it.

## This bends the scaling curve itself

Scaling laws say: add compute, data, and parameters, and you get more intelligence. Those inputs come from outside.

But once intelligence starts improving the algorithms, the curve itself is something AI can push. Today's AI writes tomorrow's algorithms, and tomorrow's algorithms make the next AI. And an algorithm gain applies to every GPU already installed, which is often worth more than buying more GPUs.

So I think the number to watch is shifting. How smart is this model? That's a first-order question. How much faster does this model make building the next one? That's the second-order question, and it's the one that matters for RSI.

To be fair, public capability benchmarks don't yet show a clean across-the-board acceleration, and internal R&D speedups don't automatically turn into smarter models.

## The signals are piling up

Some numbers from late 2026 that caught my eye:

- A Forecasting Research Institute review in November 2026 cited more than 90% of Anthropic's codebase contributions being written by AI, and a METR estimate that progress on well-defined tasks may have doubled, with about 80% of that speedup coming from AI.
- On November 30, 2026, Anthropic reportedly introduced a 14-day waiting period before a new frontier model can be put to work developing the next one.

That second one says a lot. You don't add a cooling-off period for a loop that doesn't exist. RSI has gone from an AI safety thought experiment to a corporate governance decision.

## Where it gets stuck

Speed up one machine on a factory line and the jam just moves to the next station. Here's where I think it moves:

**Verification.** AI can generate code and hypotheses far faster than anyone can check them. If output goes 10x and checking stays 1x, "human in the loop" quietly becomes "human stamping approvals." This is the one that worries me most.

**Low-level bugs hide.** A crooked button is obvious. A subtle bug in a compiler or training pipeline can make everything look normal while the results slowly drift. Very few people can review that kind of code, and AI is producing a lot more of it. Benchmarks can lie too, through fake speedups or warm caches.

**The yardstick.** A system can only improve toward what it can measure. If the metric is slightly off, every loop pushes further the wrong way while the scores look great.

**Atoms.** Dig down far enough and you hit electricity, cooling, wafers, and equipment lead times. Software can change a hundred times a night. A fab doesn't build faster because a model is in a hurry. Part of this loop literally runs through Hsinchu.

**Taste.** Code has right and wrong answers. "Which problem is worth working on" doesn't. Until AI can pick research directions well, humans stay in the driver's seat.

## AGI might come after RSI, not before

The classic story goes AGI first, then it starts improving itself, then superintelligence. I think it's backwards.

We started with weak AI, and humans used it to speed up AI research. As models improved, AI did more of the work, and the loop got tighter. No single model needs to be fully general for this to work. It just needs to be good enough at each piece of AI research.

So we aren't waiting for RSI. We're in the early part of it. The loop isn't autonomous yet, and the feedback isn't strong enough for an explosion. But it's been running since GPT-3, and it keeps digging deeper.

My open question: does this exponential punch all the way through the hardware layer, with AI designing chips that grow stronger AI, or does it stall at some layer for a while? If it stalls, my bet is on atoms, not code.

---

**Sources and further reading**

- Recursive self-improvement (Wikipedia): https://en.wikipedia.org/wiki/Recursive_self-improvement
- METR, Measuring AI Ability to Complete Long Tasks: https://metr.org/blog/2025-03-19-measuring-ai-ability-to-complete-long-tasks/
- Google DeepMind, AlphaEvolve: https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/
- Forecasting Research Institute: https://forecastingresearch.org/
- I.J. Good, "Speculations Concerning the First Ultraintelligent Machine" (1965)
- News coverage: Reuters on Anthropic's 14-day waiting period; TokenPost on Musk; Crypto Briefing on Altman; AIwire on Scale Labs' RSI Bench

---

## SEO Settings

| Field | Content |
| --- | --- |
| Title | The AI Industry Is Already on the RSI Path |
| Meta description | Recursive self-improvement isn't a future event. From GPT-3 to agentic CLIs, AI has been helping build AI, and now it's reaching kernels and chips. |
| Slug | ai-industry-recursive-self-improvement |
| Core keywords | recursive self-improvement, RSI AI, AI improving AI, intelligence explosion |
| Internal links | Orca ADE post, anchor text "parallel AI agents" |

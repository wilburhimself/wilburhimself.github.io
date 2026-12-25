---
title: "The Things We Never Wrote Down: Reflections on Software Engineering in 2026"
date: "December 25, 2026"
tags: ["architecture", "ai-engineering", "reliability", "career"]
excerpt: "A year of building and writing about production software revealed a recurring problem: the difference between what our systems guarantee and what we merely expect."
---

Production has a way of making assumptions look like guarantees.

An event arrives in order. A queue stays manageable. A retry causes no harm. A component behaves tomorrow the way it behaved yesterday. Nothing in the system necessarily guarantees any of this, but after enough uneventful deployments it gets easy to forget.

When I reread everything I published in 2026, I kept landing on the same problem. I had come at it through database performance, infrastructure, distributed systems, AI evaluation, and architecture without noticing it was one problem: the distance between what our systems guarantee and what we have learned to expect from them.

## What our systems quietly depend on

We rarely separate the assumptions we chose from the ones we inherited. Three examples from this year went wrong in three different ways.

**A contract nobody named.** In [Deploying a Third App to a Crowded Droplet with Kamal](/blog/68-deploying-kamal-to-crowded-droplet/), I set `RAILS_MAX_THREADS=3` to keep a Rails app small. In this application's configuration, that one variable sized Puma's thread pool and also every ActiveRecord connection pool. Solid Queue, which I wasn't thinking about, was set to run 5 threads against a pool of 3. It refused to run, and Puma was shut down with it ("Detected Solid Queue has gone away, stopping Puma"). The container restarted and did it again. Both components behaved as designed. The failure was in the contract between them, and the contract was a shared environment variable.

**A property that had only been observed.** In [The Most Dangerous Code Is the Code That Assumes](/blog/67-small-signals-that-predict-great-engineers/), a Sidekiq job called `user.account.external_id`. Through the UI an account always existed before its user, so the job never failed. Eleven weeks after merge, an API import staged 40,000 records with no account attached. Each enqueued two jobs, and 80,000 of them hit the queue and failed on `nil`. The missing account was the bug. The shared worker pool made it everyone else's problem: the failing jobs held every worker thread, and password-reset emails stopped for two hours. The condition had always been true in practice and nothing had ever enforced it. A property that has held so far and a property that is enforced look identical until the day they stop being the same thing.

**A mechanism with a price.** [The Outbox Pattern Isn't Free](/blog/63-the-outbox-pattern-isnt-free/) is about a pattern that fixes one failure mode, the dual write, and brings in new operational work: write amplification, retention, duplicate execution. Those responsibilities are part of the architectural decision, even when they are absent from the diagram.

Two other posts sit on the same ground. [System Boundaries Become Visible Only When Crossed Incorrectly](/blog/52-system-boundaries-become-visible-only-when-crossed-incorrectly/) gives the general case, and [Why Most Technical Migrations Fail](/blog/57-why-most-technical-migrations-fail/) covers a boundary drawn in the wrong place that nobody revisits.

Not every failure begins with a hidden assumption. The ones that stayed with me this year were rarely explained by the failing component alone. Rereading these posts, I noticed my attention had shifted. I was less interested in the component that failed than in the conditions under which we had expected it to succeed.

That changes what I look for in code review. When a system depends on a particular property, I want four answers. What makes it true? Is it enforced by the system, or only supported by evidence? Under what conditions could it stop being true? And how would we know if it already had?

The distinction in the second question matters. A database constraint enforces a property within its scope. A test shows it held under the conditions tested. A habit is an expectation based on what happened before. The `account` example fails the second question, and the Kamal example fails the third. Neither was exotic. Nobody had asked.

## What production teaches that abstractions hide

Every abstraction hides information, and some of it eventually becomes necessary to reason about the system. Much of my performance writing this year was about the moment that happens.

[Set-Based Updates in Rails](/blog/53-set-based-updates-in-rails/) took a job from four hours to eight seconds by moving a loop into SQL. [Stop Sending Embeddings as JSON](/blog/61-stop-sending-embeddings-as-json/) cut payload size by 75% and serialization latency by 98% with binary buffers. [More Threads, Less Throughput](/blog/60-more-threads-less-throughput/) traced about 240 threads to one process handling ten requests. Each worker's native math libraries had spawned a pool sized to all 24 cores, so ten workers ran as if each were alone on the machine.

In each case the unit of work the programmer could see was different from the unit the system was paying for. A simple application-level loop concealed thousands of database round trips. A payload that looked like a list of numbers was text to encode, send, and parse. JSON is a convenient interchange format, and that convenience gets expensive when the payload is mostly dense numerical arrays. A thread that looked like extra capacity competed with every other thread's idea of capacity. None of the abstractions was wrong. None was enough to reason about cost.

In several of these problems, the largest gains came from changing how much work the system did, or how that work was coordinated, instead of speeding up any single operation. [Why Performance Improvements Compound](/blog/62-performance-optimizations-compound/) is my attempt to explain why.

## AI and the limits of traditional correctness

Most of what I wrote about AI this year was about the boundary between a probabilistic component and the deterministic system around it.

Software has always dealt with nondeterminism: concurrency, network failures, eventual consistency. Even then you can usually say what a correct result looks like. Language models make another kind of uncertainty harder to avoid, which is uncertainty about the specification itself. There may be many acceptable outputs, reasonable people may disagree about which are better, and no cheap oracle says whether a given response is right. A test that passes once says little about a component like that.

In [The Two Sources of Noise Every LLM Evaluation System Must Handle](/blog/64-the-two-sources-of-noise-every-llm-evaluation-system-must-handle/), the two I examined were ambiguous inputs and inconsistent judges, and a scoreboard that merges them will mislead you. [How CLAUDE.md Actually Works](/blog/56-claude-deep-dive/) comes at the same gap from the other side. An instruction file expresses intended behavior. It does not enforce that behavior the way a database constraint enforces a property, and the distance between stating a requirement and guaranteeing it is followed becomes part of the architecture.

AI engineering inherits the responsibilities of software engineering without all of its guarantees. We still have to reason about boundaries, contracts, and failure modes, and we can no longer assume every important behavior has a precise specification or a simple assertion. [Why AI Doesn't Replace Software Architecture](/blog/65-why-ai-doesnt-replace-software-architecture/) is why I think that makes judgment worth more: when code is abundant, deciding what belongs is the hard part.

## What I learned about writing

I wrote eighteen posts and three TIL entries this year, then stopped publishing in August. Eighteen posts followed by four months of silence is a burst, not a habit. For 2027 I am setting a floor of one substantial post a month. I would rather sustain a practice than repeat a burst.

Some of the weaker posts were not wrong. That was part of the problem. The short pieces on [leading a production incident](/blog/58-lessons-from-leading-a-production-incident/) and [convincing a team to delete 20,000 lines of code](/blog/59-how-to-convince-a-team-to-delete-20000-lines-of-code/) are correct in ways that asked very little of me. I could have written them without living through what they describe. "Establish an incident commander" is true. It isn't something only I could write.

The standard I want next year is whether the work behind a post contributed something that would otherwise be missing: an observation, an experiment, a distinction, a conclusion I had to earn. Good advice alone doesn't meet it.

The posts I would still send to a colleague are the Kamal deployment, the set-based updates, and the thread-leak investigation. Each started with a problem that resisted the obvious explanation.

The Kamal post also holds one moment this year when I changed my mind in public. I fixed the cookie bug by tying the `secure` flag to `FORCE_SSL`, then admitted in the next paragraph that the fix recreated the kind of implicit coupling that caused the first bug. A shortcut I was happy with at the keyboard didn't survive being written down. I want more of that in 2027.

## What I want to investigate in 2027

AI will take up more space in my writing, but the subject remains software engineering: how we design systems, understand their behavior, and decide what we can reasonably trust about them.

The first sustained investigation will be a series on AI behavior in production systems: how we specify acceptable behavior, how we evaluate it under uncertainty, and how we contain failures when the surrounding application still needs predictable guarantees. That includes [AISpec](/blog/66-aispec-rspec-for-ai-behavior-not-outputs/), my open-source Ruby gem for testing AI behavior through behavioral contracts and statistical confidence bounds instead of exact-string assertions. I intend to hold it to the scrutiny I would give any other testing abstraction: what it guarantees, what it costs, where it fails, and whether it solves the problem I built it for. Negative results from my own tool would be more useful than a tour of its strengths.

Beyond that series, four questions will guide much of what I write next year.

**How do we define correctness when a component is intentionally nondeterministic?** What does it mean to test something whose output varies, and what can a test honestly promise?

**How do we tell a reliable system from one that has not yet met the conditions under which it fails?** The `account` example looked reliable for eleven weeks.

**How much complexity do we accept in exchange for reliability, and who pays for it?** The Outbox post answered that for one pattern. I want to ask it about retries, queues, and the other mechanisms we adopt for safety.

**How do we reason about the cost of an abstraction when the work it performs is no longer visible?**

The most useful thing I took from rereading this year's work was a question to ask of the systems I build: what am I treating as a guarantee that is only an expectation?

I want my writing next year to go there. That means documenting what worked and also working out the conditions that made it work, and the conditions under which it might stop.

There is still a lot I don't understand. I would rather spend next year writing about that than repeating what I already know.

---

*If a post this year was useful to you, tell me which one and why. It will shape what I write next.*

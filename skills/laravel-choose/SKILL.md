---
name: laravel-choose
description: Use when choosing between Laravel PHP, Laravel Go and Laravel Rust for a new or existing project, when asked "which Laravel should we use", when asked to confirm a framework someone has already picked, or when deciding whether to port, rewrite or split a Laravel app into Go or Rust.
---

# laravel-choose

Recommend Laravel PHP, Laravel Go or Laravel Rust (or a split between them) from the project's real requirements, and show the reasoning so the reader can check it.

**Announce at start:** "Using laravel-choose to pick between Laravel PHP, Go and Rust."

## Core principle

Decide from the project, not from the frameworks' ages, not from the code that already exists, and not from what the person asking already believes. Three biases pull every agent toward the same answer, and this skill exists to cancel them:

| Bias | What it sounds like | What replaces it |
|---|---|---|
| **Age** | "Go/Rust are a day old, pick PHP" | Newness is a specific risk with a date on it. Price it with the maturity check (step 5). |
| **Sunk code** | "You already have 180k lines of PHP" | Code is cheap. Price a port by what stays expensive (step 4). |
| **Confirmation** | Agreeing with the asker's lean, or with your own training-data default (PHP) | The debias checks (step 6), shown in the answer. |

Over-correcting is the same failure. Do not pick Go or Rust to look unbiased. The goal is the answer that would hold if nobody had a lean.

## Process

### 1. Refresh the facts

`references/frameworks.md` is a dated snapshot. Go and Rust were in first beta on 2026-12-01/02 and change weekly. Before deciding:

- If you can browse, check the official pages listed there for: stable releases, closed gaps, new packages, changed performance numbers. Note what changed.
- If you cannot, say the snapshot date in your answer and treat every "not available" in the snapshot as "unknown as of that date".
- Never rely on memory for Laravel Go or Laravel Rust. Your training data may predate them, and the third-party "Laravel-style" Go frameworks are different projects.

### 2. Read the project

If there is a codebase, look before asking. Record what you found:

- `composer.json`, `go.mod`, `Cargo.toml`, `package.json`: which runtime, which Laravel packages, which frontend (Inertia, Livewire, Blade, API only).
- Each Laravel package in use, translated into the **capability** it provides (Filament = admin CRUD screens; Horizon = queue dashboard; Cashier = subscription billing; Livewire = server-driven UI). Capabilities are what you compare, not package names.
- Hot paths: heavy jobs, imports, websockets, high-traffic endpoints. Size, CI, deploy target, README claims about scale.

### 3. Pin down the requirements

Fill this list. Mark each line **stated**, **found in code** or **assumed**. Ask the person only about lines whose answer could change the verdict; assume the rest and say so.

1. **Workload**: request rate now and in 12 months, background compute, websockets/realtime, CPU-bound or IO-bound.
2. **Timeline**: date of first real users or revenue, and any hard deadline.
3. **Team**: who will build and maintain it, which languages they know well, hiring plans.
4. **Capabilities needed**: admin UI, billing, auth/SSO, search, server-driven UI, realtime, etc.
5. **Cost sensitivity**: does compute cost per request affect margin or budget?
6. **Deployment**: own servers, containers, Laravel Cloud, serverless, scale-to-zero.
7. **Lifetime**: prototype, product for years, client handover.

Then, **before looking at any framework**, write the weights: which three requirements decide this project, and in what order. Do not change the weights after scoring. If you must, say so and why.

### 4. Price changes honestly (existing projects, and "port later" plans)

Agents now write and port code quickly. Ports of entire Laravel apps between these frameworks take agent-days to weeks, not developer-years, so lines already written are not a reason to stay, and lines not yet written are not a reason to wait. Price a change only by what stays expensive:

- **Data**: schema and data migrations on live production data, downtime, rollback.
- **Verification**: proving the new code behaves like the old (contract tests, parity suites, shadow traffic). This is usually the real cost.
- **Operations**: new build, deploy, monitoring and on-call runbooks.
- **People**: can the team read, review and debug the new language at 3 a.m.?
- **Missing capabilities**: a capability with no package must be built and then maintained. Building is cheap; owning it is the cost.

Apply the same pricing to every path: staying, porting now, porting only the hot path, and "start in X, move later". None of them is free and none is expensive just because of line count.

### 5. Evaluate each option, with a maturity check for anything in beta

Build a table: one row per requirement, one column per framework, each cell a short fact (not a score). Then, for each option still in beta or newly stable, run the **maturity check** and write down its answer:

1. **Date**: will it be stable (or past its announced stable window) before this project's first real users? A beta that goes stable before launch is a small risk.
2. **Specific gaps**: which capabilities this project needs are missing or unproven, per the refreshed facts? Name them.
3. **Blast radius**: if you hit a blocking bug, can you pin a version, patch it (both are MIT and open source), work around it, or move that piece elsewhere?
4. **Mitigation**: pin versions; spike the riskiest path in the first one or two weeks; keep domain logic in plain modules that do not depend on framework internals.

"It's new" may count against an option only through a named item from this check. Fewer blog posts, fewer Stack Overflow answers and "no track record" are not reasons on their own: the official docs, the source and an agent that reads both cover most of that gap. Say what is actually missing.

Laravel conventions carry over between all three (routing, models, migrations, queues, Inertia, the `laravel` CLI). A Laravel PHP team moving to Laravel Go learns Go, not a new framework. Count the language cost, not a framework cost that does not exist.

### 6. Debias checks (mandatory, and shown in the answer)

- **Symmetric skepticism**: every claim you lean on gets the same treatment. If you discount Laravel's Rust benchmark as a vendor number, you must equally discount unmeasured claims for the other side ("Octane closes the gap", "the ecosystem saves weeks"). Either find a number or mark the claim as unmeasured.
- **Equal-maturity test**: if all three were equally mature today, which would win on this project's weights? If that differs from your pick, the difference must be fully explained by named items from the maturity check. If it isn't, switch.
- **Lean test**: name the asker's lean (if any) and your own default lean (usually PHP). If your pick matches either one, list the evidence that would have produced a different answer, and confirm it is absent.
- **Steelman**: write the strongest honest case for each option you did not pick, in two or three sentences.
- **Pre-mortem**: it is 12 months later and the pick failed. Write the most likely reason, and what early signal would show it.

### 7. Write the recommendation

Use this shape, in this order:

1. **Verdict**: one of Laravel PHP, Laravel Go, Laravel Rust, or a split (e.g. "Laravel PHP app + Laravel Rust ingest service"). Include a confidence (high / medium / low) and the one-sentence reason.
2. **Deciding factors**: the top three weighted requirements and how each option fares on them.
3. **Requirements table**: from step 5, with stated / found / assumed marks.
4. **Maturity check**: for each beta option, the four answers.
5. **Debias checks**: the five results from step 6, briefly.
6. **What would change this**: observable triggers (a measured number, a date, a released package) that would flip the verdict.
7. **First steps**: what to do this week, including the spike that tests the riskiest assumption.

Size the answer to the decision. When the verdict is high confidence, keep sections 2 to 7 to a few lines each; the debias checks still appear, one line per check. Spend the length on close calls.

A split is a real option, not a hedge: use it when one part of the system has a different weight profile (e.g. an admin app that needs PHP's ecosystem next to an ingest path that needs Go or Rust throughput). Do not split just to avoid deciding.

## Quick reference: where each one tends to win

These are tendencies to test against the requirements, not answers.

| Leans toward | When |
|---|---|
| **Laravel PHP** | The project needs capabilities only the PHP ecosystem has (admin panels, billing, server-driven UI), traffic is modest so compute cost is noise, or the deploy target is PHP-only shared hosting. |
| **Laravel Go** | High concurrency or realtime, compute cost matters, the team knows or can learn Go quickly, fast builds and simple single-binary deploys matter. |
| **Laravel Rust** | Maximum throughput per core or lowest compute cost, CPU-heavy work, compile-time-checked queries and types are worth slower builds, the team can work in Rust. |
| **Split** | Parts of the system have different weight profiles. |

## Red flags: stop and redo the step

| Thought | Reality |
|---|---|
| "It's only been out a few days, so PHP is the safe choice" | Run the maturity check. Compare the stable date with the launch date. |
| "Building on an unstable framework" (when launch is after the stable window) | By launch it is not the framework you are worried about. |
| "They'd learn a new language and a new framework" | The framework conventions carry over. Count only the language. |
| "Start in PHP and revisit Go/Rust later" | Price the later move by step 4 like any other path. Deferral is a choice, not the absence of one. |
| "You already have a lot of PHP code" | Code is cheap. Price data, verification, ops and people instead. |
| "The benchmark is a vendor number" (and nothing said about PHP's claims) | Symmetric skepticism. |
| "There are no tutorials or Stack Overflow answers yet" | The docs and source exist and you can read them. Name a missing capability or drop it. |
| "The user wants Rust, so confirm it" / "The user wants PHP, so confirm it" | Lean test. Confirm only what survives the checks. |
| "To be fair, I'll pick the new one" | Over-correcting is the same bias. Use the equal-maturity test both ways. |
| "Package X doesn't exist for Go/Rust, so ruled out" | Translate it to a capability, then price building and owning it. |

## Common mistakes

- Answering from memory about Go/Rust status instead of the refreshed facts.
- Treating a package name as a requirement.
- Recommending without a timeline: the maturity check needs a launch date.
- Changing the weights after seeing which framework wins.
- A recommendation with no flip conditions, so nobody can tell when to revisit it.

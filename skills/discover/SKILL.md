---
name: discover
description: Expands a product vision into candidate features before a Feature DAG exists — product discovery via a short interview (max 5 questions), then a scored/starred list of recommended features for the developer to approve. Use before /dag, or repeatedly over a project's life to propose new features that fit the evolving vision and existing feature set (e.g. "what should we build next", "brainstorm features", "add more features todo").
---

# `/discover` Skill / Command

## Purpose

`/discover` expands a **product vision** into **candidate features**, before the Feature DAG (`/dag`) exists or as it evolves.

It does not modify the DAG directly. It proposes features; the developer approves or rejects them. Approved features become input to `/dag`.

This fills a gap most coding agents skip: **product discovery** — figuring out *what to build*, not just *how to build it*.

---

# Where it fits

```text
Idea
    ↓
Build              ← what most coding agents do today
```

Reality is iterative:

```text
Vision
    ↓
Explore ideas       ← /discover
    ↓
Select features
    ↓
Feature DAG          ← /dag
    ↓
Feature Specs         ← /feature
    ↓
Engineering
    ↓
Code
```

Full workflow:

```text
/init
    ↓
/discover
    ↓
Approve features
    ↓
/dag
    ↓
/feature
    ↓
implement
```

`/discover` is meant to be run **repeatedly** across a project's life — not just once. Each run should account for the current state of the product (existing features, prior /discover output, README/code) and propose what's new or missing.

---

# How `/discover` Should Work

Act like a product-minded co-founder, not an implementer. Interview the user briefly, then produce a scored, starred list of feature recommendations with rationale.

## Step 1 — Get or confirm the vision

If a vision/mission isn't already known (from `AGENTS.md`, README, or prior conversation), ask for it first:

> "In one or two sentences, what are we building?"

Example: *"A modern social network for developers."*

---

## Step 2 — Ask up to 5 high-value questions

Don't ask everything — ask the minimum set that meaningfully sharpens recommendations. Adapt these to the vision; skip any already answered by existing docs/code.

1. **Who are the primary users?**
2. **What is the main problem the product solves?**
3. **Which platforms?** (Web / Mobile / Desktop / API only)
4. **What matters most right now?** (Simplicity / Speed / Scale / Security / Experimentation)
5. **What products are most similar?** (e.g. Facebook, Discord, Notion, Slack, Reddit, GitHub)

Five answers is usually enough context to make strong, specific feature suggestions instead of generic ones.

---

## Step 3 — Recommend features, with scoring

For each candidate feature, evaluate on the same four 0–10 axes as before:

```yaml
feature: Bookmarks

score:
  value_to_users: 9        # 0-10
  engineering_effort: 2     # 0-10, lower = cheaper
  maintenance_cost: 1        # 0-10, lower = cheaper
  strategic_fit: 10          # 0-10, fit with stated vision
```

Combine them with this formula, used as **guidance, not a rigid cutoff** — it exists so two runs scoring the same feature the same way land in the same neighborhood, not so an agent chases an exact number:

```text
impact = value_to_users + strategic_fit        # 0-20
cost   = engineering_effort + maintenance_cost # 0-20
net    = impact - cost                          # -20..20

net >= 12   -> ★★★★★ (HIGH)
net 6-11    -> ★★★★☆ (HIGH/MEDIUM)
net 0-5     -> ★★★☆☆ (MEDIUM)
net -6-(-1) -> ★★☆☆☆ (LOW)
net < -6    -> ★☆☆☆☆ (LOW)
```

Sequencing notes (e.g. "foundational", "builds on Posts") may be mentioned in prose only — never as a structured `depends_on:` list. Structured dependencies are exclusively `/dag`'s job (see Out of Scope).

Present as a starred, tiered list, most-recommended first:

```text
Recommended Features

★★★★★ Authentication
★★★★★ Profiles
★★★★★ Posts
★★★★★ Comments
★★★★★ Notifications

★★★★☆ Bookmarks
★★★★☆ Reactions
★★★★☆ Search

★★★☆☆ Events
★★★☆☆ Marketplace
★★☆☆☆ Live Streaming
```

For each feature (or at least each ★★★★★/★★★★☆ one), briefly explain:

* Why it fits the stated vision
* Benefit to users
* Rough complexity / dependency notes (not a full spec — that's `/feature`'s job)

---

## Step 4 — Let the user approve/reject

Present the list and ask which features to accept. Accepted features are the ones the user should feed into `/dag` (as new `features:` entries with `depends_on` left for `/dag` to work out).

`/discover` should **not** write to `.graph/feature-dag.yaml` itself — that file is owned by `/dag`.

---

## State: the discovery log

`/discover` owns `.graph/discovery-log.yaml` — a structured, append-only log with one entry per run. This is what makes "skip already-answered questions" and "don't re-suggest rejected features" actually work, instead of relying on re-reading prose.

If `.graph/` doesn't exist yet (e.g. this is the very first run, before `/dag` has ever executed), create it with `mkdir .graph/` and note in the new log entry that this run bootstrapped the directory. `/dag` still exclusively owns `feature-dag.yaml` inside that same directory — `/discover` never writes to that file.

Schema, one entry appended per run:

```yaml
- date: 2026-07-22
  vision: "A modern social network for developers."
  answers:
    users: "Indie developers and small teams"
    problem: "No dev-focused social space; existing ones are noisy"
    platforms: "Web, API"
    priority: "Simplicity"
    similar_products: "Discord, GitHub, Hacker News"
  proposed:
    - feature: Authentication
      tier: HIGH
      decision: approved
    - feature: Live Streaming
      tier: LOW
      decision: rejected
  notes: "Bootstrapped .graph/ this run. User wants to stay lightweight for now, deferring anything real-time."
```

---

## Step 5 — Re-run over time, aware of current state

On every run, check what already exists using this precedence — cheapest first, and stop as soon as you have enough:

1. `.graph/discovery-log.yaml` — prior answers, proposals, and decisions
2. `.graph/feature-dag.yaml` (if `/dag` has run) — what's already been sequenced/built
3. `README.md` / `AGENTS.md` — stated vision and existing feature docs
4. A light directory/structure scan — **only** as a last resort, if 1–3 leave obvious gaps. Never mandate a full source read every run.

**Skip the interview when possible.** If `discovery-log.yaml` already has answers to all 5 questions, skip straight to Step 3's recommendations — don't re-ask. If the user's invocation signals something changed (e.g. "we pivoted to mobile-first"), treat that as **one** clarifying question, not a full re-interview. Only run the full 5-question interview when the log is empty or missing.

Example:

> *Week 1:* `/discover` suggests 18 features.
>
> *Week 3:* `/discover` reads the log, sees chat was approved and built, skips the interview, and suggests natural extensions: read receipts, typing indicators, pinned conversations, file uploads, voice messages.

Avoid re-suggesting features the user previously rejected (per the log's `decision: rejected` entries) unless the vision or context has materially changed — ask before re-proposing something explicitly turned down.

---

# Out of Scope

`/discover` should **not**:

* Write or modify `.graph/feature-dag.yaml` (that's `/dag`)
* Define structured feature dependencies / `depends_on:` lists — sequencing may only be mentioned in prose (that's `/dag`)
* Write detailed feature specs (that's `/feature`)
* Design APIs, databases, or UI
* Write code

---

# Success Criteria

A completed `/discover` run should give the developer:

* A short, answered set of discovery questions (≤5) capturing user, problem, platform, priority, and comparable products
* A scored, starred, ranked list of candidate features with rationale
* A clear approve/reject decision point
* An appended entry in `.graph/discovery-log.yaml` recording the run's answers, proposals, and decisions
* On repeat runs, only the *delta* of new/relevant features given current product state — not a full re-brainstorm from scratch, and no re-asking questions the log already answers

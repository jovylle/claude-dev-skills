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

For each candidate feature, evaluate:

```yaml
feature: Bookmarks

score:
  value_to_users: 9        # 0-10
  engineering_effort: 2     # 0-10, lower = cheaper
  maintenance_cost: 1        # 0-10, lower = cheaper
  strategic_fit: 10          # 0-10, fit with stated vision

recommendation: HIGH   # HIGH | MEDIUM | LOW
```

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

## Step 5 — Re-run over time, aware of current state

On subsequent runs, first check what already exists: `.graph/feature-dag.yaml` (if `/dag` has run), README, and the codebase. Then propose deltas, not a repeat of everything already built or already rejected.

Example:

> *Week 1:* `/discover` suggests 18 features.
>
> *Week 3:* `/discover` notices the project now has chat, and suggests natural extensions: read receipts, typing indicators, pinned conversations, file uploads, voice messages.

Avoid re-suggesting features the user previously rejected unless the vision or context has materially changed — ask before re-proposing something explicitly turned down.

---

# Out of Scope

`/discover` should **not**:

* Write or modify `.graph/feature-dag.yaml` (that's `/dag`)
* Define feature dependencies (that's `/dag`)
* Write detailed feature specs (that's `/feature`)
* Design APIs, databases, or UI
* Write code

---

# Success Criteria

A completed `/discover` run should give the developer:

* A short, answered set of discovery questions (≤5) capturing user, problem, platform, priority, and comparable products
* A scored, starred, ranked list of candidate features with rationale
* A clear approve/reject decision point
* On repeat runs, only the *delta* of new/relevant features given current product state — not a full re-brainstorm from scratch

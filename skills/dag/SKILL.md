---
name: dag
description: Creates and maintains a project's Feature Dependency Graph (Feature DAG) — the features that exist, how they depend on one another, and the order they can be implemented in. Use when the user wants to map out product features and dependencies before writing specs or code, typically after /init and /discover, and before /feature.
---

# `/dag` Skill / Command

## Purpose

`/dag` creates and maintains the project's **Feature Dependency Graph (Feature DAG)**.

Unlike `/init`, which documents AI behavior and project conventions in `AGENTS.md`, `/dag` defines the **product structure**—the features that exist, how they relate, and the order in which they can be implemented.

The Feature DAG becomes the source of truth for planning, implementation order, and parallel execution by AI agents.

---

# Overall Workflow

```text
/init
    ↓
AGENTS.md

/discover
    ↓
Approved candidate features

/dag
    ↓
Feature DAG

/feature <feature>
    ↓
Feature Specification

AI Implementation
    ↓
Code
```

Responsibilities:

* **`/init`**

  * Creates or updates `AGENTS.md`
  * Documents coding conventions
  * Describes the project
  * Defines AI behavior

* **`/discover`**

  * Expands the product vision into candidate features
  * Interviews the user (up to 5 questions)
  * Scores and recommends features for approval
  * Does not touch the DAG directly — feeds approved features into `/dag`

* **`/dag`**

  * Identifies every major feature
  * Maps feature dependencies
  * Determines implementation order
  * Produces the project's Feature DAG

* **`/feature`**

  * Expands a single feature into a detailed specification
  * Defines requirements, user stories, APIs, database, UI, validation, acceptance criteria, etc.

* **Implementation**

  * AI generates code from an approved feature specification.

---

# Goal of `/dag`

The command should answer:

* What features exist?
* Which features depend on others?
* Which features are independent?
* Which features can be implemented in parallel?
* What is the recommended implementation order?

The command should **not** design APIs or write implementation details.

It should only model the product.

---

# Repository Output

Example:

```text
.graph/
    feature-dag.yaml
```

Example:

```yaml
features:
  authentication:
    depends_on: []

  profiles:
    depends_on:
      - authentication

  friends:
    depends_on:
      - profiles

  posts:
    depends_on:
      - authentication
      - profiles

  comments:
    depends_on:
      - posts

  likes:
    depends_on:
      - posts

  notifications:
    depends_on:
      - comments
      - likes
```

---

# How `/dag` Should Work

The command should act like a senior software architect.

It should interview the user, collect enough information, and continuously refine the DAG.

If information already exists (README, PRD, documentation, existing code), it should use those as inputs before asking unnecessary questions.

---

# Information Gathering Process

## Step 1 — Understand the Product

Ask:

* What product are we building?
* What is its primary purpose?
* Who are the users?

Example:

> "A Facebook-like social network."

---

## Step 2 — Identify Major Features

Ask the user to list the major capabilities.

Example:

* Authentication
* Profiles
* Feed
* Posts
* Comments
* Likes
* Chat
* Notifications
* Search
* Groups

The AI should also suggest commonly expected features based on the product type.

---

## Step 3 — Determine Dependencies

For every feature, determine:

* Does it require another feature?
* Can it exist independently?
* What must be completed first?

Example:

Comments

Questions:

* Can comments exist without posts?
* Do comments require authenticated users?
* Can anonymous users comment?

---

## Step 4 — Validate

Check for:

* Circular dependencies
* Duplicate features
* Missing foundational features
* Incorrect ordering

The DAG must remain acyclic.

---

## Step 5 — Generate the DAG

Produce:

* Feature graph
* Dependency list
* Recommended implementation order

---

# Expected Questions

The skill should progressively ask questions such as:

## Product

* What product are we building?
* Who are the primary users?
* What problem does it solve?

---

## Features

* What major user-facing features should exist?
* Are there admin-only features?
* Are there optional future features?

---

## Dependencies

For each feature:

* What must exist before this feature?
* Does it require authentication?
* Does it depend on another feature?
* Can it be implemented independently?

---

## Validation

* Is anything missing?
* Should any feature be split?
* Are any dependencies incorrect?

---

# Deliverables

The skill should produce:

* `feature-dag.yaml`
* Visual dependency graph
* Ordered implementation plan
* List of independent features that can be built in parallel

---

# Out of Scope

The `/dag` command should **not**:

* Write code
* Design APIs
* Design databases
* Generate UI
* Write tests
* Create implementation tasks

Those belong to later stages (`/feature`, implementation, review, etc.).

---

# Success Criteria

A completed `/dag` should provide enough information that any AI coding agent can answer:

* What should be built?
* In what order?
* What depends on what?
* What can be implemented immediately?
* What remains blocked?

without needing to infer the overall product structure from the repository.

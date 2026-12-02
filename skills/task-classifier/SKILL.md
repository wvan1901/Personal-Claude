---
name: task-classifier
description: Classify incoming engineering tasks by complexity, blast radius, and architectural risk before writing code. Use when starting a new feature, bug fix, or refactor to determine whether to execute directly, scaffold first, or spawn parallel worktree subagents.
---

# Task Classifier & Routing Playbook

Before modifying any files, inspect the request and the relevant codebase (read-only) to classify the task into one of three tiers. Output the classification block first, then follow the routing rule.

## Classification Criteria

### Tier 1: Direct Execution (Low Risk / Local Scope)
- **Criteria:** Affects 1–2 files, follows existing patterns, clear acceptance criteria, no schema/API contract changes.
- **Routing:** Execute directly in the current branch and run existing tests.

### Tier 2: Scaffold & Delegate (Medium Risk / Multi-File)
- **Criteria:** Affects 3+ files, introduces new modules/endpoints, or has multiple valid implementation approaches.
- **Routing:** 
  1. Do NOT write implementation code yet.
  2. Define interfaces, types, and folder structure (scaffolding) first.
  3. Spawn an isolated subagent (or Git worktree) to implement against the scaffold.

### Tier 3: Architecture Review (High Risk / Ambiguous)
- **Criteria:** Touches auth, billing, database migrations, core state management, or lacks clear requirements.
- **Routing:** Stay strictly read-only. Present a concise architectural proposal, trade-offs, and open questions for human sign-off before delegating any edits.

## Output Format
Always start your response with:
- **Tier:** [1 / 2 / 3]
- **Blast Radius:** [Files/modules affected]
- **Routing Action:** [Direct edit / Scaffold + Subagent / Read-only approval]

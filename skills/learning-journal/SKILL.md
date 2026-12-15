---
name: learning-journal
description: Maintain a structured, modular Markdown learning journal per session for any technical topic (coding, architecture, debugging, tooling, workflows, or system setup). Use when completing significant setup/implementation, solving non-trivial bugs, learning new concepts, or when the user asks to document a session.
---

# Learning Journal Maintenance (Per-Session Protocol)

Record learning sessions, technical decisions, and permanent changes in a structured, modular Markdown format—applicable to any domain (programming, application architecture, databases, AI/automation, networking, or systems/servers).

## 1. Journal Location (Universal)

- Use `~/learning-journal/` by default (or an existing `learning-journal/` directory in the active workspace).
- If the directory does not exist yet, ask the user to confirm the target location before creating it.

## 2. Session Criteria (Selective Journaling)

- **Always Journal:**
  - Learning an important new concept, design pattern, or technology.
  - Building a new feature, service, or architecture.
  - Solving a complex bug and uncovering its root cause and lessons learned.
  - Making permanent changes to system configuration, workflows, or infrastructure.
  - Explicit user instruction to document the session.
- **Skip / Do Not Journal:**
  - Quick or casual Q&A, trivial typo fixes, or temporary experiments that leave no lasting knowledge or permanent changes.
- **Gray Area:**
  - Ask the user for brief confirmation before creating a new session directory.

## 3. Session Directory Structure

1. Check the latest session number in `<journal_dir>/README.md`.
2. Create a new directory using the format:
   `<journal_dir>/session-<XX>-<topic_name>/`
   (e.g., `session-02-auth-jwt-flow` or `session-03-docker-networking`).
3. Populate the session directory with:
   - `README.md`: Summary of session goals, key takeaways/decisions, brief timeline, and module table of contents.
   - Modular `.md` files: Split notes by concept/topic for easy reference (e.g., `core-concepts.md`, `root-cause-debugging.md`, `architecture-decisions.md`).

## 4. Update Master Index

Always update the master index table in `<journal_dir>/README.md` whenever a new session is created or completed using this row format:

```markdown
| **Session XX** | DD MMM YYYY | Main Topic | [session-XX-topic-name/](session-XX-topic-name/README.md) |
```

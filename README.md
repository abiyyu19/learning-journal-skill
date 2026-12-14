# Learning Journal Skill

An Agent Skill that turns your AI sessions (coding, debugging, architecture, tooling, or system setup) into a structured, modular Markdown learning journal.

## What It Does
- Filters sessions using **Selective Journaling** (captures key concepts, root-cause fixes, and permanent setups; skips trivial Q&A).
- Organizes notes into `~/learning-journal/session-<XX>-<topic>/` with a session `README.md` and modular topic `.md` files.
- Keeps the master index (`~/learning-journal/README.md`) automatically updated.

## Installation (Antigravity Plugin)
```bash
git clone https://github.com/abiyyu19/learning-journal-skill.git /tmp/learning-journal-skill
agy plugin install /tmp/learning-journal-skill
```

## Standalone Skill (Other Agents)
Copy or symlink `skills/learning-journal` into your agent's skills directory (e.g., `~/.agents/skills/learning-journal`).

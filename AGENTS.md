# AGENTS.md

Guidance for coding agents working in this repository.

## Overview

This is a collection of agent skills written in Markdown. There is no build step, package manager or automated test suite.

- `.agents/skills/<skill-name>/SKILL.md`: one folder per skill, holding the real files. Codex and Antigravity read skills here.
- `.claude/skills/<skill-name>`: a relative symlink to the matching folder in `.agents/skills/`, for Claude Code
- `README.md`: overview for people, including the skills table
- `test.md`, `test.html`: local scratch files for trying skills, ignored by git

## Writing a skill

- Create the skill in `.agents/skills/`, then link it from the repository root. Link each skill, not the whole `skills/` folder:

  ```sh
  ln -s ../../.agents/skills/<skill-name> .claude/skills/<skill-name>
  ```

- Name the folder in lowercase kebab-case, and use the same value for `name` in the front matter.
- Start `SKILL.md` with YAML front matter:

  ```yaml
  ---
  name: skill-name
  description: What it does, when to use it, and when not to.
  argument-hint: "[optional arguments]"
  ---
  ```

- Agents choose a skill from its `description`, so include phrases a user would really type, plus nearby tasks it should not handle.
- State the default behavior and output, so the agent rarely needs to ask.
- Include at least one input and output example.
- Keep each skill self-contained: it must still work when its folder is copied elsewhere.

## Making changes

- Edit skills in `.agents/skills/`. Never replace a link in `.claude/skills/` with a copy.
- When you add, rename or remove a skill, update its link in `.claude/skills/` and the skills table in `README.md`.
- If a tool's skill folders change, update the locations and install steps in `README.md`.
- Check a changed skill by running it on a real example, including any edge case you changed.
- Keep secrets and personal data out of skills and samples.

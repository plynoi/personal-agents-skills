# AGENTS.md

Guidance for coding agents working in this repository.

## Overview

This is a collection of agent skills written in Markdown. There is no build step, package manager or automated test suite.

- `.claude/skills/<skill-name>/SKILL.md`: one folder per skill
- `README.md`: overview for people, including the skills table
- `test.md`, `test.html`: local scratch files for trying skills, ignored by git

## Writing a skill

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

- When you add, rename or remove a skill, update the table in `README.md`.
- Check a changed skill by running it on a real example, including any edge case you changed.
- Keep secrets and personal data out of skills and samples.

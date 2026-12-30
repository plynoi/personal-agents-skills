# Personal Agent Skills

A personal collection of skills for [Claude Code](https://claude.com/claude-code). A skill is a folder with a `SKILL.md` file that tells the agent how to handle one kind of task.

## Skills

| Skill | What it does |
|---|---|
| [markdown-to-html](.claude/skills/markdown-to-html/SKILL.md) | Converts Markdown to clean, semantic HTML from an editor selection, pasted text or a whole file |

## Install

**In this repository:** open the folder in Claude Code. Skills in `.claude/skills/` are picked up automatically.

**In all your projects:** copy the skill to your personal skills folder, from the root of this repository:

```sh
mkdir -p ~/.claude/skills
cp -R .claude/skills/markdown-to-html ~/.claude/skills/
```

## Use

Type the skill's name as a command:

```text
/markdown-to-html path/to/file.md
```

Or ask in your own words, such as "convert the selection to HTML". By default:

- Selected or pasted Markdown comes back as an HTML code block.
- A file is converted to an `.html` file beside the original, which is kept.

## Add a skill

Create `.claude/skills/<skill-name>/SKILL.md`, then add it to the table above. [AGENTS.md](AGENTS.md) has the conventions.

## License

[MIT](LICENSE.md)

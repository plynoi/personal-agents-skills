# Personal Agent Skills

A personal collection of skills for [Claude Code](https://claude.com/claude-code), [Codex](https://developers.openai.com/codex) and [Antigravity](https://antigravity.google). A skill is a folder with a `SKILL.md` file that tells the agent how to handle one kind of task.

## Skills

| Skill | What it does |
|---|---|
| [markdown-to-html](.agents/skills/markdown-to-html/SKILL.md) | Converts Markdown to clean, semantic HTML from an editor selection, pasted text or a whole file (`.md`, `.txt` or other text formats) |

## Where skills live

| Tool | One project | All your projects |
|---|---|---|
| Codex | `.agents/skills/` | `~/.agents/skills/` |
| Antigravity | `.agents/skills/` | `~/.agents/skills/` |
| Claude Code | `.claude/skills/` | `~/.claude/skills/` |

The steps below copy a skill into `.agents/skills/`, then link it from `.claude/skills/` so that all three tools share one copy. This repository is set up the same way.

If the Antigravity IDE doesn't find a skill in `~/.agents/skills/`, copy it to `~/.gemini/config/skills/` instead.

## Install

Clone or download this repository, then run the commands from its root folder. To install another skill, replace `markdown-to-html` with its name.

### macOS and Linux

**Project level** (one project). Set `PROJECT` to your project's folder:

```sh
PROJECT=/path/to/your-project

mkdir -p "$PROJECT/.agents/skills" "$PROJECT/.claude/skills"
cp -R .agents/skills/markdown-to-html "$PROJECT/.agents/skills/"
ln -s ../../.agents/skills/markdown-to-html "$PROJECT/.claude/skills/markdown-to-html"
```

**User level** (all your projects):

```sh
mkdir -p ~/.agents/skills ~/.claude/skills
cp -R .agents/skills/markdown-to-html ~/.agents/skills/
ln -s ../../.agents/skills/markdown-to-html ~/.claude/skills/markdown-to-html
```

If you don't use Claude Code, skip the `ln` command. To update a skill later, run only the `cp` command again.

### Windows

**Manual copy:** copy the `.agents\skills\markdown-to-html` folder into the folder for your tool:

| Tool | Project level | User level |
|---|---|---|
| Codex, Antigravity | `your-project\.agents\skills\` | `%USERPROFILE%\.agents\skills\` |
| Claude Code | `your-project\.claude\skills\` | `%USERPROFILE%\.claude\skills\` |

**PowerShell:** this copies the skill once and links it with a directory junction, which doesn't need administrator rights:

```powershell
$Target = $HOME                          # user level
# $Target = "C:\path\to\your-project"    # project level

$Skill = "markdown-to-html"
New-Item -ItemType Directory -Force "$Target\.agents\skills", "$Target\.claude\skills" | Out-Null
Copy-Item -Recurse -Force ".agents\skills\$Skill" "$Target\.agents\skills\"
New-Item -ItemType Junction -Path "$Target\.claude\skills\$Skill" -Target "$Target\.agents\skills\$Skill"
```

A junction only works on your own computer. If you commit the project to git, copy the folder into `.claude\skills\` instead.

Git for Windows may also check out this repository's own link in `.claude\skills\` as a small text file. Always copy from `.agents\skills\`, which holds the real files.

## Use

Ask in your own words, such as "convert the selection to HTML". In Claude Code, you can also type the skill's name as a command:

```text
/markdown-to-html path/to/file.md
```

The file can be `.md`, `.txt` or any other text format that contains Markdown.

The skill asks where to save the result, unless you already said:

- **New file:** creates an `.html` file beside the original, which is kept.
- **Existing file:** replaces the Markdown in the original file with HTML tags. For a selection, only the selected text changes.
- **Show in chat:** offered for selections. Markdown pasted into the chat always comes back this way.

## Add a skill

Create `.agents/skills/<skill-name>/SKILL.md`, link it from `.claude/skills/`, then add it to the table above. [AGENTS.md](AGENTS.md) has the conventions.

## License

[MIT](LICENSE.md)

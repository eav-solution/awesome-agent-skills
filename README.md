# Awesome Agent Skills

Skills for AI coding agents such as Claude Code, Codex, and OpenClaw. Each `.skill` file is a ZIP archive containing a skill folder with its `SKILL.md` and any supporting files.

## Skills

| Skill | What it does |
|---|---|
| [macos-disk-cleanup](macos-disk-cleanup.skill) | Audit macOS disk usage and reclaim space after the user approves each safety tier. |
| [person-research](person-research.skill) | Build an evidence-backed profile of a person using public sources. |
| [rapidraw](rapidraw.skill) | Edit and export photos with the RapidRAW CLI. |
| [research2html](research2html.skill) | Turn technical research into an HTML guide with sources, examples, and diagrams. |

## Install

Download a `.skill` file. If your agent reads skills from a directory, extract the archive into the appropriate destination below. For example, run `unzip macos-disk-cleanup.skill -d ~/.codex/skills/` after creating the destination directory if needed.

| Agent | Destination |
|---|---|
| Claude Code (global) | `~/.claude/skills/` |
| Claude Code (per project) | `<repo>/.claude/skills/` |
| Codex | `~/.codex/skills/` |
| OpenClaw | `~/.openclaw/skills/` |

Restart the agent after extraction so it can discover the new skill.

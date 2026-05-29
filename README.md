# explainer-skills

A small collection of [Claude Code](https://claude.com/claude-code) skills for turning systems, code, and plans into clear visual explanations.

## Skills

| Skill | What it does |
|---|---|
| [`architecture-explainer`](architecture-explainer/) | Generates a multi-page, self-contained HTML reference that explains a system's architecture at the altitude an engineer needs to *validate* the design — plain language, honest tradeoffs and invariants, no marketing voice. |

## Install

Copy a skill folder into your skills directory:

```bash
# user-level (available everywhere)
cp -R architecture-explainer ~/.claude/skills/

# or project-level
cp -R architecture-explainer /path/to/your/project/.claude/skills/
```

Then invoke it from Claude Code, e.g. *"explain this service's architecture"*.

## License

MIT — see [LICENSE](LICENSE).

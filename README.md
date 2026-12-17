# claude-skill-memory-promotion

A Claude skill that reconciles the memory stores Claude Code (and optionally claude.ai) accumulate over time — `CLAUDE.md` and `rules/`, auto-memory (`MEMORY.md` + topic files, personal and per-project), and claude.ai's web-chat memory — so the same instruction doesn't drift out of sync or get duplicated across them.

No MCP server, external API, or network access required — it only reads and writes local Claude Code config files.

## Why you need this

The longer you use Claude, the more your instructions fragment:

- You correct Claude's behavior in one project. It sticks there. Weeks later in a different project, you make the same correction again — because the lesson never left project memory.
- You add a rule to `CLAUDE.md` or `rules/`. Months later, the same rule also exists as an auto-memory entry, slightly reworded. Now Claude loads two versions of it; if they ever drift apart, behavior becomes unpredictable.
- You capture a sharp debugging pattern in project memory. It's clearly universal, but it sits in `.claude/projects/that-one-project/memory/` forever — because there's never an obvious moment to promote it.

Left alone, these stores drift. Instructions duplicate, contradict, and stagnate. You end up re-teaching Claude things it already knows, in multiple places.

This skill does a single pass across all your memory stores, extracts any generalizable lessons from project memory, and proposes exactly what to promote and what to retire — writing nothing until you confirm. One invocation replaces what would otherwise be a manual diff across every `CLAUDE.md`, rules and topic file you own.

## Install

### Claude Code

Copy the `memory-promotion/` folder into your skills directory:

```bash
git clone https://github.com/the-c0d3r/claude-skill-memory-promotion.git /tmp/claude-skill-memory-promotion
cp -r /tmp/claude-skill-memory-promotion/memory-promotion ~/.claude/skills/memory-promotion
```

Or as a project-scoped skill, copy it into `.claude/skills/memory-promotion/` inside a specific project instead of `~/.claude/skills/`.

This skill only works in Claude Code — it reconciles local files (`CLAUDE.md`, `rules/*.md`, `MEMORY.md`, project memory) that don't exist outside it. On claude.ai, there's nothing to install: paste your web-chat memory into a normal conversation and ask Claude to reconcile it against your other stores instead.

## Use

Ask Claude to "clean up my memory", "review my memory", "sync memory", "promote this to my rules", or "promote this to CLAUDE.md" — the skill triggers automatically on requests like these. It always proposes a summary of changes and waits for confirmation before writing anything.

Promoted rules go into the matching file in `~/.claude/rules/` if that folder exists, and into `~/.claude/CLAUDE.md` otherwise.

See [`memory-promotion/SKILL.md`](memory-promotion/SKILL.md) for the full instructions the skill follows, and [`TESTING.md`](TESTING.md) for the triggering/functional test results and how to reproduce them.

## License

MIT — see [LICENSE](LICENSE).

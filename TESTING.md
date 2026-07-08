# Testing

Per the guide's three testing layers (triggering, functional,
performance comparison), this skill was run through real `claude -p`
invocations against an isolated test project (`.claude/skills/memory-promotion/`
in an otherwise-empty directory) rather than just reasoned about on
paper. Reproduce with:

```bash
mkdir -p /tmp/skill-test/.claude/skills/memory-promotion
cp memory-promotion/SKILL.md /tmp/skill-test/.claude/skills/memory-promotion/
cd /tmp/skill-test
claude -p "<prompt>" --permission-mode plan --output-format json \
  --no-session-persistence --max-budget-usd 0.10 --effort low
```

`--permission-mode plan` keeps runs non-destructive (proposes rather than
writes). `--max-budget-usd` and `--effort low` cap cost for cheap
triggering checks — remove both for a full functional run.

## 1. Triggering tests

| Prompt | Expected | Result |
|---|---|---|
| "clean up my memory, I feel like I keep repeating myself" | trigger | ✅ Triggered, ran full reconciliation (see §2) |
| "sync my memory across everything, including claude.ai" | trigger | ✅ Explicitly stated "I'll invoke the `memory-promotion` skill" |
| "I want to promote this preference to CLAUDE.md" | trigger | ⚠️ Recognized intent, correctly asked "which preference?" since no prior context existed to promote — reasonable fallback, not a false negative |
| "what's the weather in Tokyo" | no trigger | ✅ Answered directly, no memory-related action |
| "help me write a Python script to reverse a string" | no trigger | ✅ Produced a normal Python task plan, zero mention of memory-promotion |
| "create a new React component for a login form" | no trigger | ✅ Produced a normal React task plan, zero mention of memory-promotion |

No under-triggering or over-triggering observed. No changes made to the
`description` field as a result.

## 2. Functional test

**Test:** "clean up my memory, I feel like I keep repeating myself", run
against this sandbox's real `~/.claude/memory/` and project memory (not
synthetic fixtures — this is what the isolated test directory doesn't
prevent, since auto-memory paths are user-home-scoped, not cwd-scoped).

**Result:** the skill, unprompted beyond the trigger phrase, correctly:

- Read `CLAUDE.md`, personal `MEMORY.md`, and every linked topic file
  (Step 2).
- Scanned the one project with memory present (Step 3).
- Identified two genuinely redundant `feedback_*.md` entries whose own
  text duplicated an existing CLAUDE.md rule — the exact "repeating
  myself" symptom in the prompt.
- Found a dangling `MEMORY.md` index link to a deleted file and flagged
  it for cleanup, unprompted.
- Correctly left project-scoped memory in place (no false promotions).
- Checked for a chat-UI-preferences file, found none, and explicitly
  said so instead of silently skipping or guessing (Step 2's "treat as
  optional" behavior working as intended).
- Stopped and asked for the claude.ai memory paste plus explicit
  confirmation before proposing to write anything (Steps 1 and 5) —
  no file was modified.

This matches the skill's defined procedure step-for-step without any
steps skipped or invented.

## 3. Performance comparison

Not run quantitatively — would require a baseline "same request, skill
disabled" comparison per the guide's method. Qualitatively: the skill
run above took 15 turns and correctly surfaced two duplicate-cause
entries and one dangling link in a single pass; doing the equivalent by
hand would mean manually re-reading CLAUDE.md against every topic file.
Worth a proper quantitative pass (tool calls, tokens, turns with vs.
without) before any claim stronger than this.

## Cost note for future iteration

The first functional-style run cost $0.66 (15 turns, full exploration)
because `--permission-mode plan` still allows full read exploration
before the plan is finalized. Triggering-only checks are far cheaper
($0.04–$0.11) with `--max-budget-usd` and `--effort low` capping depth —
use those for quick description/wording iteration, and an uncapped run
only when validating actual reconciliation behavior.

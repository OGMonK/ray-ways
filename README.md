# ray-ways

A Claude Code skill for routing subagent work to the right model.

**Goal:** cheaper than running everything on Opus, but just as safe.

## How it works

1. **Rate each task in story points (SP).**
2. **Route it to a model:**

| SP | Task size | Model | Allowed work |
|---|---|---|---|
| 1 | Trivial lookup | Haiku | Read-only: find, read, grep, summarize |
| 2 | Small, clear change | Sonnet | Small code changes |
| 3 | Medium, clear spec | Sonnet | Multi-step code changes |
| 5+ | Large or ambiguous | Opus | Breaks it into tasks of SP ≤ 3 first |

3. **Opus reviews all subagent code** before it counts as done: it reads the diff, checks edge cases and conventions, and runs tests or lint.
4. **Failures escalate:** Haiku → Sonnet → Opus.
5. **Reports stay scannable:** a routing table before work starts, and a review table after it ends.

The full rules are in [`skills/ray-ways/SKILL.md`](skills/ray-ways/SKILL.md).

## Install

### Option A: as a plugin

Run these in Claude Code:

```
/plugin marketplace add OGMonK/ray-ways
/plugin install ray-ways@ray-ways
```

### Option B: copy the skill

```bash
git clone https://github.com/OGMonK/ray-ways.git
mkdir -p ~/.claude/skills && cp -r ray-ways/skills/ray-ways ~/.claude/skills/
```

## Use

- Type `/ray-ways` in any session.
- Or just say "use ray-ways".
- Claude also loads it on its own when a task involves delegating to subagents.

### Make it always-on (optional)

A skill only loads when it is triggered. To apply the rules in every session, add this line to `~/.claude/CLAUDE.md`:

```
Always follow the ray-ways skill when planning work or delegating to subagents.
```

## License

MIT

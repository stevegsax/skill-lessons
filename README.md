# skill-lessons

A Claude Code skill that runs a retrospective on the current session. When you ask
for it, Claude looks back over the conversation, surfaces moments worth learning
from, and — for the ones you accept — writes them to your global Claude config so
they take effect in every future session and project.

This skill is interactive. Claude proposes lessons; you accept, edit, or drop each
one. Nothing is persisted without your sign-off.

## Using it

Trigger the skill at any point in a session:

- Type `/skill-lessons`.
- Or ask in plain language: "let's do a session retro", "what lessons did we learn
  here?", "capture the lessons from this session".

It will **not** fire on a generic critique, a summary request, or a code review —
only on an explicit retrospective ask.

Once it's running, follow-up turns stay in scope without re-invoking it:

- "accept the first two"
- "reword that one — it's too vague"
- "skip the API lesson"

## What it captures

Lessons fall into exactly three categories. Anything that doesn't fit is dropped
rather than stretched to fit.

| Category | What it is |
| -------- | ---------- |
| **User correction** | A moment you redirected Claude's approach ("don't do that", "use Y instead", "we don't do X here"). Captures the rule the correction implies. |
| **Outdated implicit knowledge** | A background assumption — about an API, library, tool, version, or path — that turned out wrong, where a future session would trip the same way. |
| **Recurring error pattern** | A mistake made more than once in the session, or one you've flagged as a repeat across sessions. A single slip is not a pattern. |

Deliberately out of scope: project-specific quirks (use per-project memory instead),
restatements of existing `CLAUDE.md` rules, one-off mistakes, and successful
approaches.

## How a retrospective goes

1. **Scan** — Claude reads back through the session and collects candidate moments,
   citing each turn so you can verify it.
2. **Draft** — each candidate becomes a structured lesson: a slug, a one-line
   description, the rule, the evidence, and when it applies.
3. **Present** — the drafts come back as a numbered list for you to accept, edit, or
   drop. If nothing surfaced, Claude says so and stops.
4. **Persist** — accepted lessons are written to the three locations below.
5. **Confirm** — Claude reports the paths written and the count per category.

If a new candidate overlaps an existing lesson, Claude proposes a merge — showing the
current rule, the new evidence, and a combined version — instead of creating a
duplicate.

## Where accepted lessons go

Each accepted lesson is written to three places:

| Purpose | Path |
| ------- | ---- |
| Per-lesson file | `~/.claude/memory/lessons/<slug>.md` |
| Global index (auto-loaded each session) | `~/.claude/CLAUDE.md` § `## Lessons from past sessions` |
| Session log | `${XDG_DATA_HOME:-$HOME/.local/share}/claude-skill-lessons/sessions/<timestamp>.md` |

The global index is the part that changes Claude's behavior: it loads into the
preamble of every session. New entries go at the top (most recent first). The index
is kept trimmed — once it passes 30 entries, Claude flags it and offers to prune
older or redundant lessons rather than letting the preamble bloat.

The per-lesson files and session logs are the durable record behind each index line,
so you can review the full rule, the evidence, and the originating session later.

## Repository layout

```text
skill-lessons/
├── SKILL.md             # Agent-facing instructions Claude loads when the skill fires
├── README.md            # This file
└── .markdownlint.jsonc  # markdownlint-cli2 config for the docs in this repo
```

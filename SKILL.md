---
name: skill-lessons
description: >
  Use this skill ONLY when the user invokes `/skill-lessons` or explicitly
  asks for a "session retrospective", "lessons from this session",
  "what should I learn from this", or similar. The skill reviews the
  current conversation for moments worth learning from — user
  corrections, outdated implicit knowledge, and recurring error
  patterns — and proposes lessons to persist globally for future
  sessions. Examples that DO trigger: "/skill-lessons", "let's do a
  session retro", "what lessons did we learn here?", "capture the
  lessons from this session". Examples that do NOT trigger: "what did
  you learn about X?" (a topic question), "review my code" (a code
  review), "did I do anything wrong?" (a vague critique request),
  "summarize this session" (a summary, not a retrospective). Trigger
  on the explicit retrospective framing, not on inferred intent.
---

# skill-lessons

A session retrospective skill. When the user asks for it, look back
across the current conversation and surface lessons worth carrying
into future sessions — then persist the accepted ones globally so
they take effect in every project.

## When to fire

Trigger **only** when the user explicitly asks for a retrospective on
the current session. The literal `/skill-lessons` invocation is the
clearest signal; phrases like "lessons from this session", "session
retro", "what should I take away from this" also qualify. Do not
trigger on generic critique, summary, or code-review requests.

Once active, follow-up turns ("accept that one", "reword the second",
"skip the API one") stay in scope without re-invocation.

## What counts as a lesson

Three categories. Each lesson must fit one of these — if it doesn't,
it doesn't belong here. Be strict; a small set of sharp lessons
beats a long list of weak ones.

### 1. User corrections

A moment where the user redirected your approach: "no, don't do
that", "stop", "we don't do X here", "use Y instead", or a
non-verbal correction (e.g., they reverted your edit and tried
again). Capture the *rule* the correction implies, not the surface
phrasing.

Strong signals:
- The user gave a directive that contradicted what you were doing.
- The user expressed frustration tied to a specific behavior.
- The user explicitly asked you to remember or never repeat
  something.

### 2. Outdated implicit knowledge

A moment where your background assumption about an API, library,
tool, version, file path, or convention turned out wrong **and** the
correction is something a future session would reasonably trip over
the same way. Skip one-off project quirks (those belong in project
memory, not global lessons).

Strong signals:
- A function/flag/file you referenced didn't exist or had been
  renamed.
- A library behavior you assumed had changed in a recent version.
- A tool's default or invocation syntax was not what you expected.
- A convention you applied was superseded by a newer pattern.

### 3. Recurring error patterns

A mistake you made more than once in the session — or a mistake the
user has flagged as something you do repeatedly across sessions. A
single mistake is not a pattern; capture only when there's a
repetition signal.

Strong signals:
- You hit the same error twice and only the second fix worked.
- The user said "you did this last time too" or "you keep doing X".
- You wrote three variations of the same bug before noticing.

## Workflow

Five steps. Do them in order and surface progress to the user; this
skill is interactive, not autonomous.

### Step 1 — Scan the conversation

Read backwards through the current session and collect candidate
moments for each of the three categories. Cite the turn briefly so
the user can verify (e.g., "around the moment you said 'no, mock
the file system instead'").

If a candidate doesn't clearly fit one of the three categories,
drop it. Don't stretch.

### Step 2 — Draft each lesson

For each accepted candidate, draft a structured lesson:

- **Name**: a short kebab-case slug (e.g., `prefer-fd-over-find`).
- **Description**: one-line summary that future-you can scan for
  relevance.
- **Rule**: the lesson itself — what to do, what to avoid.
- **Why**: the evidence from this session (1–2 sentences, no
  quotes).
- **How to apply**: when this kicks in — what situation, what
  signal, what action.

Be concrete. A lesson that says "be careful with X" is useless. A
lesson that says "when modifying X, first check Y because Z" is
useful.

### Step 3 — Present candidates

Present the drafts as a numbered list. For each, show name,
description, rule, why, and how-to-apply. Then ask the user which
to accept, edit, or drop. The user has the final say on every
lesson.

If no candidates surfaced, say so plainly and stop. Don't manufacture
lessons to fill space.

### Step 4 — Persist accepted lessons

For each accepted lesson, perform **all three** writes:

**4a. Per-lesson file** at
`~/.claude/memory/lessons/<slug>.md`:

```markdown
---
name: <slug>
description: <one-line summary>
metadata:
  type: feedback
  category: correction | outdated-knowledge | error-pattern
  recorded: <YYYY-MM-DD>
  source-session: <session-log-filename>
---

<rule>

**Why:** <evidence from session>

**How to apply:** <when this kicks in>
```

Create `~/.claude/memory/lessons/` if it doesn't exist.

**4b. Global index entry** in `~/.claude/CLAUDE.md` under a
`## Lessons from past sessions` section. If the section doesn't
exist yet, append it to the end of the file. Each entry is one
line:

```
- **<slug>** — <description> _(category, YYYY-MM-DD)_
```

Insert new entries at the top of the section (most recent first).
Keep the section trimmed to the most useful lessons — if it grows
past 30 entries, flag this to the user and offer to prune older
or redundant ones rather than letting it bloat the global preamble.

**4c. Session log** at
`${XDG_DATA_HOME:-$HOME/.local/share}/claude-skill-lessons/sessions/<YYYY-MM-DD-HHMMSS>.md`:

```markdown
---
recorded: <YYYY-MM-DD HH:MM:SS>
cwd: <current working directory at time of session>
lessons:
  - <slug-1>
  - <slug-2>
---

# Session retrospective — <YYYY-MM-DD HH:MM:SS>

Brief paragraph (3–5 sentences) describing what the session was
about and what surfaced. Then a section per accepted lesson with
its full content inlined (rule, why, how-to-apply, category).
```

Create the sessions directory if needed. One file per retrospective
invocation, even if multiple are run in one session (use a fresh
timestamp).

### Step 5 — Confirm

Report what was written: paths, slugs, and the count per category.
Keep this terse — the user already saw the proposals.

## Resolving the XDG path

In Bash:

```bash
SESSIONS_DIR="${XDG_DATA_HOME:-$HOME/.local/share}/claude-skill-lessons/sessions"
mkdir -p "$SESSIONS_DIR"
```

Honor `XDG_DATA_HOME` if set; fall back to `~/.local/share`. Do not
hard-code `~/.local/share`.

## What NOT to capture

Stay strict. These pollute the global preamble and erode signal:

- **Project-specific quirks.** If the lesson only applies to one
  codebase, suggest the user save it via the per-project auto-memory
  system instead — don't write it globally.
- **Restatements of CLAUDE.md.** If the rule is already in
  `~/.claude/CLAUDE.md`, don't duplicate it. Update or sharpen the
  existing line if helpful, but don't create a new lesson file for
  it.
- **Single-incident mistakes that aren't pattern-worthy.** One typo
  isn't a lesson. One forgotten flag isn't a lesson.
- **Praise or successful approaches.** The user explicitly excluded
  surprising successes from this skill's scope.
- **Ephemeral session state.** Current task, in-progress work, what
  files were touched — none of that belongs in lessons.
- **Code patterns derivable from the repo.** If reading the code
  would teach the lesson, the lesson is not worth saving.

If you're unsure whether to capture something, lean toward dropping
it. The cost of a noisy global preamble is higher than the cost of
re-learning a marginal lesson next time.

## Locations cheat sheet

| Purpose                  | Path                                                                                |
|--------------------------|-------------------------------------------------------------------------------------|
| Per-lesson files         | `~/.claude/memory/lessons/<slug>.md`                                                |
| Global index (auto-load) | `~/.claude/CLAUDE.md` § `## Lessons from past sessions`                             |
| Session log              | `${XDG_DATA_HOME:-$HOME/.local/share}/claude-skill-lessons/sessions/<timestamp>.md` |

## Editing existing lessons

If the user runs the skill and a candidate overlaps with an existing
lesson at `~/.claude/memory/lessons/<slug>.md`, propose an *update*
rather than a duplicate: show the current rule, the new evidence,
and a merged version. The user accepts or rejects the merge.

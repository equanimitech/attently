---
name: later
description: Put this session down with a date. Writes a brief that lasts and one to-do in Things that leads back to it. Nothing starts by itself.
argument-hint: "friday | next week | eventually, and what to pick up"
disable-model-invocation: true
---

The user wants to stop here and come back later. Write a brief a fresh agent can resume from, weeks from now, then set the cue.

**1. Resolve when.** Run `date` first; do not guess today.

| They say | Pass |
|---|---|
| a day or a span ("friday", "in 2 weeks") | that date, `YYYY-MM-DD` |
| "next week" | the coming Monday |
| "next month" | the 1st of next month |
| "eventually", "at some point", or no time at all | `someday` |

Any other words in the arguments say what the next session is for; tailor the brief to them.

**2. Write the brief.** The first three lines, in this order, one line each:

```
next: <the one thing to do first; it becomes the to-do's title>
blocked on: <whom or what, or "nothing">
resume: <the exact command, file, or step to restart from>
```

These three lines go into Things, which syncs: no secrets, no personal data. Then the body, which stays on this machine:

- What was decided and why, what was tried and failed, what is still open.
- What could go stale by then: open PRs, versions, other people's answers, and how to check each.
- "Suggested skills": which ones the next agent should call.
- Reference specs, plans, commits and diffs by path or URL instead of copying them. Redact sensitive information here too.

Transcripts are swept after about 30 days, so never point to this conversation: whatever matters is in the brief.

**3. Save it and set the cue**, in one call, from the project directory. Pick a short kebab-case slug.

```bash
"${CLAUDE_PLUGIN_ROOT}/bin/attently-later" <YYYY-MM-DD|someday> <slug> <<'ATTENTLY_BRIEF'
<the brief>
ATTENTLY_BRIEF
```

It adds the `cwd:` and `state:` lines, never overwrites an earlier brief, and prints `brief:`, `cue:` and `back:`.

**4. Close.** One line: the resolved date with its weekday, and that it was sent to Things. Then:

- `cue: none set`: say so plainly, and give the `back:` command to keep.
- Uncommitted or unpushed work in the brief's `state:` line: name it. Do not commit or push unless asked.
- In a cloud container (`$CLAUDE_CODE_REMOTE` is `true`): say the brief is lost when the container is reclaimed, and offer to commit it to the branch.
- Otherwise: this tab can be closed.

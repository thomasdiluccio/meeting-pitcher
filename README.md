# Meeting pitcher

A Claude Code skill that turns a rough meeting idea into a ready-to-use package: a title, a calendar invite description, and a structured introduction to open the meeting with.

## What it produces

Given a brief description of your meeting, the skill generates:

1. **Title** — short and descriptive, suitable for a calendar invite
2. **Calendar invite description** — 2-4 sentences giving invitees enough context to understand why they're being invited and what to expect
3. **Meeting introduction** — a Why / What / How / So what breakdown, written in full sentences, ready to be read aloud or shared in a thread before the meeting starts

## Installation

Copy `SKILL.md` into your Claude Code skills directory:

```bash
~/.claude/skills/meeting-pitcher/SKILL.md
```

Claude Code will pick it up automatically on next launch.

## Usage

Invoke it explicitly:

```
/meeting-pitcher I need to set up a prioritization meeting with engineering and design to decide which project we kick off next quarter.
```

Or just describe your meeting naturally — the skill triggers on phrases like "set up a meeting", "create a meeting", "write a meeting description", or "help me pitch this meeting."

## Example output

**Prompt:** "We had a failed release last week that caused 2 hours of downtime. I need to get the team together to understand what happened and agree on what we're changing going forward."

---

**Title:** Release postmortem: what happened and what changes

**Calendar invite description:**

Last week's release caused 2 hours of downtime. This session is for the team to walk through what happened, identify the root causes, and agree on concrete changes to prevent a repeat. Come prepared to share your perspective on the incident. We'll leave with a shared account of the failure and a clear set of actions owned by specific people.

**Meeting introduction:**

**Why:** Last week's release went wrong and took the product down for 2 hours. That's not just a technical failure: it affects customer trust and team confidence. We owe it to ourselves and to our users to understand exactly what happened and make sure it doesn't happen again.

**What:** We'll cover the timeline of the incident, what we know about the root causes, what we tried during the response, and what gaps the failure exposed (in our process, our tooling, or our communication).

**How:** We'll start with a shared timeline built from everyone's input, then move into root cause analysis as a group. This is a blame-free session: we're looking at systems and processes, not individuals. Everyone should contribute their piece of the picture.

**So what:** By the end, we'll have a shared, agreed account of what failed and why, and a short list of specific changes we're committing to, with owners and timelines.

Does anyone have anything to add before we start?

---

## Writing style

The skill follows these conventions:

- Sentence case for all titles and headers
- No em dashes
- No semicolons in running text
- Direct and confident tone — no hedging language

## License

MIT

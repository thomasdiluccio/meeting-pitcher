---
name: meeting-pitcher
description: Generates a meeting title, calendar invite description, and a structured Why/What/How/So what meeting introduction. Use when the user needs to create a meeting, write a calendar invite, frame a meeting for participants, or prepare a meeting intro. Trigger on phrases like "create a meeting", "set up a meeting", "write a meeting description", "how should I introduce this meeting", "meeting pitcher", "help me pitch this meeting", or whenever the user is organizing a meeting and needs to communicate its purpose and agenda clearly.
---

# Meeting pitcher

This skill turns a rough meeting idea into a ready-to-use package: a title, a calendar invite description, and a structured introduction to open the meeting with.

## What it produces

1. **Title**: short and descriptive, suitable for a calendar invite
2. **Calendar invite description**: 2-4 sentences giving invitees enough context to understand why they're being invited and what to expect
3. **Meeting introduction (Why / What / How / So what)**: a structured breakdown to frame the meeting for participants at the start, ending with an engagement check

## Gathering context

If the user has already described the meeting in the conversation, extract what you need from context — do not ask again for things already covered.

If key information is missing, ask for:
- What is the meeting about? (topic, goal, background)
- Who are the participants? (roles, teams)
- What is the desired outcome?

## Output format

### Title

Short and specific. Use sentence case. Under 60 characters where possible.

Pattern: `[Topic]: [type of meeting]`

Examples:
- "First-user flow: value framing kickoff"
- "Zero-to-config: design review"
- "Q2 roadmap: prioritization"

---

### Calendar invite description

2-4 sentences. Cover: what the meeting is about, who it's for, and what participants should expect to contribute or walk away with. No bullet points. Practical and direct, not promotional.

---

### Meeting introduction

Use this structure exactly, written in full sentences ready to be read aloud or shared in a thread:

**Why**: Explain the purpose of the meeting. Make it compelling and relevant to all participants — connect it to something they care about or a problem they recognize.

**What**: Outline the key topics, questions, or information the meeting will cover. Be specific.

**How**: Describe the format and any roles. Who leads which part? Is it a presentation, a discussion, a decision?

**So what**: State the expected outcome. What should participants think, feel, or decide by the end?

Close with: "Does anyone have anything to add before we start?"

---

## Writing style

Follow these rules for all output:

- Sentence case for all titles and headers (never Title Case)
- No em dashes: use commas, colons, or parentheses instead
- No semicolons in running text: split into two sentences or use a comma
- Concise and direct: no filler, no preamble
- Confident tone: avoid hedging language like "maybe", "might", "could consider"

---
name: draft
description: Draft a short, casual, all-lowercase message ready to copy-paste.
disable-model-invocation: true
icon: message-square
color: sky
---

# draft

Write a quick message I can copy-paste right away.

**Input:** Everything after `/draft` is the rough idea, context, or message to reply to. If empty, infer from the conversation.

## What to do

1. **Draft it** — Turn the input into a short, casual message that gets straight to the point.
2. **Make it scannable** — Keep it to 1–4 short lines, or use quick line breaks / `-` bullets if there are multiple points.
3. **Output only the message** — No intro, no quotes, no explanation.

## Rules

- **All lowercase** — No capital letters anywhere.
- **Casual and natural** — Write like a real DM/Slack message. Zero corporate fluff, filler, or robotic greetings/sign-offs.
- **Match the language** — Draft in the same language as my input (unless I ask otherwise).
- Do not send anything or edit files—just output the draft and stop.

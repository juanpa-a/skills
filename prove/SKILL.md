---
name: prove
description: Spin up a fresh sub-agent to independently test and verify the work.
disable-model-invocation: true
icon: shield
color: green
---

# prove

Stop trusting your own context. Have a fresh sub-agent test and check the work.

**Input:** Everything after `/prove` is what to check. If empty, verify the changes from your last task.

## Config

- Read `~/.skills.yaml` and `.skills.yaml` first. Project file wins per key.
- **Models:** Nth sub-agent gets the Nth `models` entry. Wrap around if short.
- Bad config or model name: tell me and use the session model.

## What to do

1. **Spawn verifier** — Start 1 fresh verifier (a sub-agent with zero prior thread history).
2. **Hand off verbatim** — Pass my original request verbatim, plus the diff and any local URLs, endpoints, or auth context needed to test.
3. **Test for real** — Don't just read the code:
   - **Backend:** Hit the endpoints with `httpie` (`http`) and check status codes, response shapes, and error cases.
   - **UI:** Exercise the flow with **Chrome DevTools MCP** and check behavior, layout, console errors, and network requests.
4. **Report back** — Return a short list of findings (real bugs, broken assumptions, missing requirements)—plus what you actually tested—or confirm it passes.

## Rules

- Never verify your own work in the main thread.
- Do not paraphrase my original request when delegating.
- Prefer live verification (`httpie` / Chrome DevTools MCP) over code inspection alone.
- Feature wiki active: save raw output to its evidence directory and return the paths.
- Only report real findings. Skip nitpicks and style preferences.
- Do not fix anything until I give the go-ahead.

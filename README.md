# Tickwyn for Gemini CLI

Tickwyn times each AI turn and session in Gemini CLI. There is nothing to start
or stop: hooks record when a turn begins and ends, on your computer only. Times
are estimates of active AI working time, not evidence for payroll or performance
ratings. Tickwyn is a Braivex product, independent of and not affiliated with
Google. More at https://tickwyn.braivex.com.

## Install

```
gemini extensions install https://github.com/moose9200/tickwyn-gemini
```

Review the hooks it asks you to allow, then restart Gemini CLI. Check it with
`/hooks panel` inside a session. Needs Node on PATH (24.13 or newer targeted,
POSIX hosts) and git.

Update: `gemini extensions update tickwyn`. Remove: `gemini extensions uninstall tickwyn`.

Gemini CLI does not print a line from the hook. Times show in the Tickwyn VS Code
extension status bar and, if you choose to sync, the dashboard.

## What it hooks

`SessionStart`, `BeforeAgent`, `BeforeTool`, `AfterTool`, `AfterAgent` and
`SessionEnd`, each running `node timer.cjs` with a 1.5 second timeout. The hook
prints nothing to stdout, so Gemini CLI always continues.

## Data handling

- **Reads personal data?** Transiently. Gemini CLI passes each hook a payload
  that can include the session ID and working directory. The hook reads it in
  memory and never reads transcripts.
- **Stores?** Only timestamps, a random task ID, an HMAC-keyed session ID, state,
  confidence and a simple model ID, in owner-only files (0600) under
  `~/.ai-timetrack` on your machine. It never stores prompts, responses, file
  contents or tool arguments.
- **Sends data anywhere?** No. The hook makes no network calls.
- **Retention:** local only, until you delete `~/.ai-timetrack`. Uninstalling
  stops collection.

## Licence

Free to use; see `LICENSE` and `NOTICE.md`. `timer.cjs` is bundled from
Braivex's own source (`connectors/hook.ts`, built with `CONNECTOR=gemini-cli`).

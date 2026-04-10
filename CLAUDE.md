# Jules CLI Workflow

Jules is an async coding agent from Google. Tasks are dispatched to Jules remotely; results are pulled back as patches.

## Requirements

- `jules login` — authenticate once before any dispatch
- This repo must have a GitHub remote (`git remote add origin <url>`) — Jules operates on GitHub repos
- `jules` must be on PATH (installed via `npm i -g @google/jules`)

## jules-run Commands

```bash
./jules-run dispatch "add unit tests for auth.js"
./jules-run dispatch --parallel 3 "refactor the API layer"
./jules-run dispatch --repo owner/repo "fix the login bug"

./jules-run list

./jules-run pull 123456
./jules-run apply 123456

./jules-run teleport 123456
```

## Session Lifecycle

1. `dispatch` — sends prompt to Jules, prints session ID, appends to `.jules-sessions`
2. Jules works asynchronously on the GitHub repo (minutes to hours)
3. `list` — shows all tracked session IDs and their prompts
4. `pull <id>` — downloads the patch Jules produced
5. `apply <id>` — downloads and applies the patch to the working tree
6. `teleport <id>` — clones repo, checks out Jules branch, applies patch

## Dispatch from CWD Content

Pipe content directly into dispatch:

```bash
cat TODO.md | ./jules-run dispatch
cat src/main.js | ./jules-run dispatch "refactor this file"
gh issue list --assignee @me --limit 1 --json title | jq -r '.[0].title' | ./jules-run dispatch
```

## Parallel Sessions

```bash
./jules-run dispatch --parallel 3 "write tests for each module"
```

Creates 3 independent Jules sessions for the same prompt. All session IDs are saved to `.jules-sessions`.

## Session Storage

`.jules-sessions` — tab-separated `ID\tPROMPT`, one per line. Excluded from git via `.gitignore`.

## Non-Obvious Behaviors

- `jules` npm package is a wrapper that downloads a Go binary to `%TEMP%/jules_tmp/jules.exe` on first run. If temp is cleared, it re-downloads silently on next invocation.
- `dispatch` parses the session ID from `jules new` stdout using `grep -oE '[0-9]{5,}'`. If Jules outputs an ID shorter than 5 digits or changes format, parsing fails with a clear error.
- `jules new` requires the CWD repo to have a GitHub remote configured — local-only git repos will not work even if git is initialized.

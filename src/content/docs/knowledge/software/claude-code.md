---
title: "Claude Code"
tags:
  - "ai"
  - "llm"
  - "productivity"
---

My setup of [Claude Code](https://code.claude.com/docs/en/overview):

- Terminal: [Rex](/knowledge/software/terminal/)
- Dotfiles and aliases: [pyxelr/my-terminal](https://github.com/pyxelr/my-terminal)
- More tools, skills and `CLAUDE.md` templates: [LLM](/knowledge/llm/llm/)

## Setup

- instructions: `~/.claude/CLAUDE.md` only contains `@~/AGENTS.md` ← one source of truth for every agent tool (my `AGENTS.md` is in the [dotfiles](https://github.com/pyxelr/my-terminal/tree/main/dotfiles)). Claude Code loads a project's `AGENTS.md` on its own only when there is no `CLAUDE.md`, so the shim stays
- permissions in `~/.claude/settings.json`, in three lists:
  - `deny` ← blocked without asking: reading secrets (`~/.ssh`, `.env` files, keys) and a few commands such as force-push and `git reset --hard`
  - `ask` ← Claude asks first: anything that changes something, e.g. `kubectl delete`/`apply`, `rm -rf`, push to `main`
  - `allow` ← runs without asking: only read-only commands like `git log`, `kubectl get` or `npm outdated`, so the list stays small
  - ⚠️ `Read(~/.ssh/**)` in `deny` only blocks the Read tool. A Bash command such as `cat` or `python3 -c` can still read the file, so never put those in `allow`
  - ⚠️ Bash rules match the command as typed: `Bash(kubectl get *)` does not match `kubectl -n ns get pods` ← put flags after the subcommand (`kubectl get -n ns pods`)

## Diff viewer

![Claude Code in Rex on the left, with adiff showing its changes on the right](images/claude-code-rex.png)

- [adiff](https://github.com/pyxelr/adiff) ← my own tool and my main diff viewer: from any directory, it opens what the agent changed in [tuicr](https://github.com/agavra/tuicr) and sends my line comments back to the agent
  - install: `brew install pyxelr/tap/adiff`, then run `adiff` (aliases `d` and `dif`)
  - it finds changes by scanning the repos below the folder of each agent pane in Rex, and through a Claude Code hook (setup in the [README](https://github.com/pyxelr/adiff#the-claude-code-hook-optional))
  - in tuicr: `[C]` comments on a line, `[Y]` exports, and I pick the agent pane that gets the review pasted unsent
  - `adiff -l` picks a change with [fzf](https://github.com/junegunn/fzf), `adiff --list` prints them numbered and `adiff 2` opens the second one
- `/diff` and lazygit only see the repo of the directory they were started in ← nothing shows when Claude edits a repo elsewhere, which is why I use adiff

## Sessions

- `/rename <name>`, then `claude --resume <name>` ← two sessions can share a name, then use the id
- `/branch` or `claude --resume <id> --fork-session` ← forks the session into its own, listed as "(Branch)" in `/resume`
- `[CTRL]` + `[U]` clears the input without stopping the running task ← `[ESC]` would interrupt it

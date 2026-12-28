# Claude Code 101: Getting Started

Claude Code is an AI coding agent that runs in your terminal. It can read your project, edit files, run commands, and check its own work.

**Contents:** [Setup](#setup) · [Core concepts](#core-concepts) · [Main workflow](#main-workflow-explore--plan--code--commit) · [Shift+Tab modes](#permission-modes-shifttab) · [CLAUDE.md](#claudemd) · [Skills](#skills) · [Hooks](#hooks) · [Which one to use](#claudemd-vs-skills-vs-hooks) · [Cheat sheet](#cheat-sheet)

---

## Setup

You need a paid Claude subscription, a Claude Console account, or access through a supported cloud provider.

```bash
# macOS, Linux, WSL
curl -fsSL https://claude.ai/install.sh | bash

# Or with Homebrew
brew install --cask claude-code
```

For Windows, see the [official quickstart](https://code.claude.com/docs/en/quickstart).

Open a new terminal, then start Claude Code from your project folder:

```bash
claude --version
cd /path/to/your/project
claude
```

Log in when prompted, then try a safe first question:

```text
What does this project do, and where is the main entry point?
```

---

## Core concepts

### Agent

A chatbot only replies with text. An **agent** uses tools to work towards a goal.

> **Agent = model (reasons) + tools (act) + loop (repeats until done)**

Claude Code's tools let it search and edit files, run shell commands, use git, and search the web. It can also start **subagents**, which work in their own separate context and report back a summary.

### Context

**Context** is everything Claude can see right now: your messages, the files it has read, command output, and `CLAUDE.md`. It all has to fit in a limited **context window**.

As the window fills, older details can get lost, so keep it focused:

| Do this | Why |
| :-- | :-- |
| Mention files with `@path/to/file` | Gives Claude the right file immediately |
| Run `/clear` between unrelated tasks | Starts with a fresh context |
| Run `/compact` during a long task | Summarizes the conversation to free up space |
| Run `/context` | Shows what is using the space |
| Use subagents for large searches | Keeps the file contents out of your main context |

Claude Code also compacts automatically when the window is nearly full. Put rules that must survive between sessions in `CLAUDE.md`, not only in chat.

### Agentic loop

For each task, Claude repeats three phases until the work is complete:

```text
Your prompt
    │
    ▼
Gather context ──► Take action ──► Verify results ──► Done
    ▲                                    │
    └────────── not finished yet ────────┘
```

For example, given "fix the failing test", Claude runs the test, reads the error, finds the code, edits it, and runs the test again.

You are part of the loop: press `Esc` to interrupt and redirect Claude at any time.

**The loop works best when Claude can verify its work.** Give it a test, build, or lint command that clearly passes or fails.

---

## Main workflow: Explore → Plan → Code → Commit

Use this for changes that touch several files or where the approach is unclear. For a typo or one-line fix, just ask directly.

### 1. Explore

Press `Shift+Tab` until the status bar shows **plan mode**, then let Claude read before it changes anything.

```text
Read @src/auth and explain how login and sessions work. Don't change anything yet.
```

### 2. Plan

Stay in plan mode and ask for an approach.

```text
I want to add Google login. Which files need to change?
Create a step-by-step plan, including edge cases and how we will test it.
```

Review the plan carefully. Correcting a plan is much cheaper than correcting code.

### 3. Code

Approve the plan, choose how much freedom Claude gets, and include a check.

```text
Implement the plan. Write tests for the callback handler,
run the test suite, and fix any failures.
```

### 4. Commit

Review the diff yourself before committing.

```text
Show me a summary of the changes and the test output.
Then commit with a clear message and open a PR.
```

Opening a GitHub PR is easiest with the `gh` CLI installed and signed in.

---

## Permission modes (Shift+Tab)

Permission modes control what Claude can do without asking you. Press `Shift+Tab` to switch, and **check the status bar to see the active mode**.

```text
Manual ──► Accept edits ──► Plan ──► Auto ──► back to Manual
```

| Mode | What happens | Use it for |
| :-- | :-- | :-- |
| **Manual** | Asks before most edits and commands | Sensitive work or unfamiliar code |
| **Accept edits** | Edits project files and runs common file commands (including `rm`) without asking; most other commands still ask | Changes you will review with `git diff` |
| **Plan** | Researches and proposes; normally no file edits until you approve | Exploring and planning |
| **Auto** | Runs without routine prompts while a classifier checks actions for safety | Longer tasks with a clear goal |

Things to know:

- Recent versions usually **start in Auto mode**. From there, the first `Shift+Tab` goes to Manual.
- Auto appears only when it is available for your account, model, and settings.
- Plan mode is not a complete read-only lock, because shell commands run during planning can still change files.
- To start directly in a mode, run `claude --permission-mode plan`.
- `--dangerously-skip-permissions` bypasses nearly all checks. Use it only in an isolated container or VM.

**Recommended while learning:** Plan to explore → Manual or Accept edits to code → review the diff → commit.

---

## CLAUDE.md

`CLAUDE.md` holds project instructions that Claude loads **at the start of every session**. Run `/init` to generate a first version, then trim it.

| Location | Applies to |
| :-- | :-- |
| `./CLAUDE.md` | This project; commit it to share with your team |
| `./CLAUDE.local.md` | This project, only you; add it to `.gitignore` |
| `~/.claude/CLAUDE.md` | All your projects |

Example:

```markdown
# Commands
- Install: pip install -r requirements.txt
- Run one test file: pytest tests/test_auth.py

# Conventions
- Use the error helpers in src/errors.py

# Gotchas
- Integration tests need DATABASE_URL set
```

Tips:

- Keep it short (under 200 lines). Every line uses context in every session.
- Include what Claude can't easily work out from the code.
- Be specific: "Run `pytest` before committing", not "test your changes".
- If you correct the same mistake twice, add a rule.
- Never put secrets in it.

---

## Skills

A **skill** is a reusable set of instructions for a particular task. Claude sees its short description up front, but loads the full instructions only when needed.

Create `.claude/skills/review-changes/SKILL.md`:

```markdown
---
name: review-changes
description: Reviews uncommitted changes for bugs and missing tests. Use when the user asks for a review before committing.
---

1. Run `git status` and `git diff HEAD`, and read any new untracked files.
2. Look for bugs, unhandled edge cases, and exposed secrets.
3. Check that new behavior has tests.
4. List problems by severity with file and line. Do not edit files.
```

Run it with `/review-changes`, or let Claude pick it up when your request matches the description.

- **Project skills:** `.claude/skills/<name>/SKILL.md`
- **Personal skills:** `~/.claude/skills/<name>/SKILL.md`
- For skills with side effects, such as a deployment, add `disable-model-invocation: true` so only you can start them.

---

## Hooks

A **hook** runs automatically at a specific point in Claude Code's lifecycle. Claude may miss an instruction in `CLAUDE.md`, but a matching hook always fires.

| Event | When it runs | Example use |
| :-- | :-- | :-- |
| `PreToolUse` | Before a tool runs | Block edits to protected files |
| `PostToolUse` | After a tool succeeds | Format an edited file |
| `Notification` | When Claude needs your attention | Send a desktop alert |
| `Stop` | When Claude finishes responding | Check that tests pass |

This example stops Claude's file-editing tools from changing `.env`. It needs [`jq`](https://jqlang.org/) installed. Add it to `.claude/settings.json`:

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "if jq -r '.tool_input.file_path' | grep -qE '(^|/)\\.env$'; then echo 'Blocked: do not edit .env' >&2; exit 2; fi"
          }
        ]
      }
    ]
  }
}
```

Exit code `2` blocks the action and sends the error message back to Claude. This hook does not cover changes made through shell commands.

Run `/hooks` to confirm it loaded. Hooks run with your user permissions, so read any hook before you use it.

---

## CLAUDE.md vs skills vs hooks

| | CLAUDE.md | Skill | Hook |
| :-- | :-- | :-- | :-- |
| **Purpose** | Facts and conventions | Repeatable procedures | Automatic actions and enforced rules |
| **Loads or runs** | Every session | When needed or called | When its event fires |
| **Guaranteed?** | No, Claude interprets it | No, Claude interprets it | Yes, it fires on every matching event |
| **Example** | "We use pytest" | "How we do a release" | "Never edit `.env`" |

**Rule of thumb:** always need to *know* it → `CLAUDE.md`. Sometimes need to *do* it → skill. *Must* happen every time → hook.

---

## Cheat sheet

| Command or key | Action |
| :-- | :-- |
| `Shift+Tab` | Switch permission mode |
| `Esc` | Interrupt Claude |
| `@file` | Add a file to your prompt |
| `/help` | List available commands |
| `/init` | Generate `CLAUDE.md` |
| `/context` | See context usage |
| `/clear` | Start a fresh conversation |
| `/compact` | Summarize the conversation |
| `/resume` | Return to an earlier conversation |
| `/hooks` | View configured hooks |

### Habits to follow

1. Start from a clean git state so changes are easy to review or undo.
2. Write specific prompts: name the file, the problem, and what "done" looks like.
3. Plan before large changes.
4. Always give Claude a way to verify its work.
5. Ask for evidence, such as test output, rather than accepting "it works".
6. Review the diff before every commit.

### Try it yourself

1. Open a small project, run `claude`, and generate a `CLAUDE.md` with `/init`.
2. Switch to plan mode and ask for a plan for one small improvement.
3. Approve it, let Claude implement and test it, then review the diff.
4. Create the `review-changes` skill above, run it, and commit.

---

## Learn more

- [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works)
- [Best practices](https://code.claude.com/docs/en/best-practices)
- [Permission modes](https://code.claude.com/docs/en/permission-modes)
- [CLAUDE.md and memory](https://code.claude.com/docs/en/memory)
- [Skills](https://code.claude.com/docs/en/skills)
- [Hooks guide](https://code.claude.com/docs/en/hooks-guide)

Claude Code changes often. If something here differs from what you see, follow the official docs.

# 🤖 Claude Code Tips

> A curated cheatsheet from Boris Cherny's **"Mastering Claude Code in 30 Minutes"** talk.  
> Boris Cherny is the creator of Claude Code at Anthropic.

---

## 📦 Installation

```bash
npm install -g @anthropic-ai/claude-code
claude   # launch Claude Code
```

---

## ⚙️ I. Initial Setup — Slash Commands

| Command | Description |
|---|---|
| `/allowed-tools` | Customize which tools Claude can use without repeated prompts |
| `/terminal-setup` | Enables Shift+Enter for multi-line prompts |
| `/theme` | Set colour scheme (light, dark, Daltonize) |
| `/install-github-app` | Tag `@claude` on GitHub issues/PRs |
| `/config` | Manage settings like notifications |

---

## 💬 II. Codebase Q&A (Best Starting Point)

> Anthropic uses this to reduce new hire onboarding from weeks down to **2–3 days**.

**Example prompts:**

```
"How is @RoutingController.py used?"
"How do I make a new @app/services/ValidationTemplateFactory?"
"Why does recoverFromException take so many arguments? Look through git history to answer."
"Why did we fix issue #18383 by adding the if/else in @src/login.ts?"
"In which version did we release the new @api/ext/PreHooks.php API?"
"Look at PR #9383, then carefully verify which app versions were impacted."
"What did I ship last week?"
```

> **Tip #1:** Use codebase Q&A to get familiar with Claude Code's capabilities.  
> **Tip #2:** Practice prompting — learn what Claude "gets" vs. what needs more context.

---

## 🛠️ III. Editing Code & Using Tools

**Useful prompts:**

```
"Propose a few fixes for issue #8732, then implement the one I pick."
"Identify edge cases not covered in @app/tests/signupTest.ts, then update tests. think hard."
"commit, push, pr"
"Use 3 parallel agents to brainstorm ideas for how to clean up @services/aggregator/feed_service.cpp."
```

**Iterative workflows:**

| Workflow | Best For |
|---|---|
| Explore → Plan → Confirm → Code → Commit | Complex changes |
| Write Tests → Commit → Code → Iterate → Commit | TDD |
| Write Code → Screenshot → Iterate | UI development |

> **Tip #3:** Teach Claude your team's tools: `"Use the barley CLI to check error logs. Use -h to learn how."`  
> **Tip #4:** Tailor the workflow to the task type.

---

## 📁 IV. Giving Claude Context

**`CLAUDE.md` file hierarchy:**

| File | Scope |
|---|---|
| `/<enterprise root>/CLAUDE.md` | Org-wide policy (enterprise) |
| `~/.claude/CLAUDE.md` | Personal global context |
| `<project-root>/CLAUDE.md` | Project context, committed to Git |
| `<project-root>/CLAUDE.local.md` | Local overrides, NOT in Git |

**Custom slash commands:**  
Define `.md` files in `.claude/commands/`:
```
~/.claude/commands/foo.md  →  invoke with /user:foo
```

**At-mention files:**  
Type `@src/components/Button.tsx` to pull a file into the current context.

> **Tip #5:** More context = smarter Claude.  
> **Tip #6:** Keep `CLAUDE.md` concise. Decide if context loads automatically or lazily via `@` mentions.

---

## ⌨️ V. Key Keyboard Shortcuts

| Key | Action |
|---|---|
| `Shift+Tab` | Auto-accept file edits |
| `Shift+Tab` (×2) | Enter Plan mode |
| `#` | Create a memory (saves to `CLAUDE.md`) |
| `!` | Enter Bash mode; output added to context |
| `@` | Add a file/folder to context |
| `Esc` | Cancel current operation |
| `Double-Esc` | Jump back in history |
| `Ctrl+R` | Show verbose output / Claude's "thought process" |

---

## 🔧 VI. Scripting with the SDK

```bash
# Run a prompt with restricted tool access, output as JSON
claude -p "what did i do this week?" \
  --allowedTools Bash(git log:*) \
  --output-format json

# Pipe in/out like a Unix utility
git status | claude -p "what are my changes?" --output-format=json | jq '.result'
```

---

## 🔀 VII. Multi-Claude (Parallel Sessions)

Spin up **3–5 git worktrees** at once, each with its own Claude session — described as the **single biggest productivity unlock**.

**Methods:**
- Multiple repo checkouts in separate terminals
- Git worktrees (built into Claude Desktop)
- SSH + TMUX for remote sessions
- GitHub Actions for CI automation

**Shell aliases tip:**
```bash
# Name worktrees and hop between them in one keystroke
alias za='cd ~/worktrees/a && claude'
alias zb='cd ~/worktrees/b && claude'
alias zc='cd ~/worktrees/c && claude'
```

---

## ⭐ Top Power Tips (from Boris himself)

### 1. Invest in your `CLAUDE.md`
After every correction, end with:
> *"Update your CLAUDE.md so you don't make that mistake again."*

Claude is surprisingly good at writing rules for itself. Keep iterating until Claude's mistake rate measurably drops.

### 2. Give Claude a way to verify its own work
This **2–3x's the quality of results**. Have it take a screenshot, run tests, open a browser, or use a background agent to verify when done.

### 3. Start sessions in Plan mode
Hit `Shift+Tab` twice. Go back and forth until the plan is solid, then switch to auto-accept and let Claude execute — great for PRs, bug investigations, and performance analysis.

### 4. Use slash commands for repeated workflows
Check them into Git under `.claude/commands/`. Boris uses `/commit-push-pr` daily.

### 5. Automate repeated prompts with `/loop` and `/schedule`

```
/loop every 30min "check Slack and Gmail and surface anything needing attention"
```

- `/loop` — runs on an interval while the session is active
- `/schedule` — persists even when the terminal is closed (Desktop or Cloud tasks)

---

## 🔗 Resources

- [Claude Code Docs](https://docs.anthropic.com/en/docs/claude-code)
- [How Boris Uses Claude Code](https://howborisusesclaudecode.com/)
- [Boris Cherny on X](https://x.com/bcherny)
- [Original talk on YouTube](https://www.youtube.com/watch?v=6eBSHbLKuN0)

---

*Last updated: April 2026 — based on Boris Cherny's "Mastering Claude Code in 30 Minutes" talk.*

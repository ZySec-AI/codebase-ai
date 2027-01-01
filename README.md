<p align="center">
  <img src="assets/logo.svg" alt="codebase" width="800"/>
</p>

<p align="center">
  <img src="https://img.shields.io/npm/v/codebase-ai" alt="npm version" />
  <img src="https://img.shields.io/npm/dm/codebase-ai" alt="npm downloads" />
  <img src="https://img.shields.io/github/license/ZySec-AI/codebase" alt="license" />
  <a href="https://github.com/ZySec-AI/codebase/stargazers"><img src="https://img.shields.io/github/stars/ZySec-AI/codebase?style=social" alt="GitHub stars"></a>
  <a href="https://github.com/ZySec-AI/codebase/actions/workflows/ci.yml"><img src="https://github.com/ZySec-AI/codebase/actions/workflows/ci.yml/badge.svg" alt="CI" /></a>
  <a href="https://securityscorecards.dev/viewer/?uri=github.com/ZySec-AI/codebase"><img src="https://api.securityscorecards.dev/projects/github.com/ZySec-AI/codebase/badge" alt="OpenSSF Scorecard" /></a>
</p>

---

> **~95% fewer tokens.** Claude reads one 500-token snapshot instead of exploring thousands of files. Instant context, every session. Secret detection, circuit breakers, and token-awareness built in.

---

## Install

> Requires Node.js 20+. For the autonomous loop, also install [Claude Code](https://www.npmjs.com/package/@anthropic-ai/claude-code) and run `gh auth login`.

```bash
npm install -g codebase-ai
```

Then in your project:

```bash
codebase
```

That's it. Scans your project, picks a provider/model, and starts Claude Code with full context.

---

## What it does

`codebase` is a vibecoding loop built around three ideas:

- **Codebase = brain.** One scan writes a compact snapshot (`.codebase.json`) — your stack, commands, open issues, recent decisions. AI reads this instead of exploring files. ~95% fewer tokens, instant context.
- **GitHub = memory.** Issues, PRs, and labels are the persistent state. The loop can restart anytime and pick up where it left off.
- **Claude = execution.** Slash commands give AI a complete workflow: simulate real users, fix bugs, run tests, commit, ship.

Multiple developers can jump into the same loop. Commit `.codebase.json` and `.claude/commands/` — everyone gets the same context and commands.

### Built-in resilience

- **Secret detection** — scans `.env` and config files for leaked AWS keys, GitHub tokens, private keys, and 20+ other credential patterns. Warns without exposing values.
- **Circuit breaker** — stops hammering GitHub API when it's down. Auto-recovers after 60s cooldown. Falls back to cached data.
- **Exponential backoff** — transient network errors retry automatically with jitter to avoid thundering herd.
- **Token budget awareness** — auto-slims responses when the manifest is too large for context. Grade your context health with `codebase tokens`.
- **License detection** — flags copyleft dependencies that may require source disclosure.

### Traceability — every prompt, every close, audited

`codebase setup` installs a `prompt-capture` hook that writes every user prompt to a project-local audit log (`.codebase/prompts.jsonl`, mode `0600`). The hook runs in a detached background subshell so it never blocks the prompt. Optional mirror to GitHub is **opt-in**: export `CODEBASE_PROMPT_MIRROR=1` (or pass `--mirror`) to have prompts that reference `#N` / `GH-N` / an issue URL surface as comments on that issue. Secrets (JWT, PEM blocks, prefixed cloud keys, bearer tokens) are redacted before write or mirror; if anything matched, the mirrored snippet is replaced with a generic placeholder.

The MCP server enforces the audit chain in code, not just in prose:

- `close_issue` requires a `comment` AND a `reason` (`fixed | wont-fix | duplicate | not-reproducible | obsolete`). It closes the issue first, then posts a structured comment with reason + evidence + commits + trace footer. If the comment post fails, the issue is still closed (recoverable via `comment_issue`) — the timeline can never show `Closed: …` on an issue that's still open.
- `comment_issue` adds typed comments (`status | evidence | decision | close-reason | note`) with a stable trace footer.
- `update_issue` posts a status comment alongside label/assignee changes so timeline flips are visible.
- `link_commits_to_issue` finds commits referencing an issue and posts a single consolidated evidence comment.
- `get_prompt_history` returns the captured prompts that triggered work on an issue, so resumed sessions know the user's original intent.

You get a complete chain: **prompt → status comment → commits → close comment with reason + evidence**. The chain is reconstructible from GitHub alone. See `docs/ARCHITECTURE.md` § *Traceability layer* for the full design.

---

## The loop

<p align="center">
  <img src="assets/loop.svg" alt="codebase loop animation" width="800"/>
</p>

Or run the entire loop hands-free with one command:

```
/vibeloop
```

| Command     | What it does                                                                                                                                |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------- |
| `/simulate` | Opens your app in a real browser. Acts like real users. Fixes bugs inline, tracks complex ones as GitHub Issues.                            |
| `/build`    | Reads open issues, picks the highest priority, implements the fix, tests it, commits, closes the issue. Repeats.                            |
| `/launch`   | Checks quality gates (open bugs, test suite, UX score). If all pass: bumps version, tags release, merges to main, publishes GitHub Release. |
| `/vibeloop` | **Runs everything.** Continuous `/simulate → /build → /launch` loop. Zero intervention.                                                     |

First time? Run `/setup` in Claude Code to create `docs/PRODUCT.md` and your first milestone.

---

## Quick start

**Level 1 — Give Claude memory of your project** (Node.js only)

```bash
cd your-project
codebase
```

Scans your project and wires everything: `.codebase.json`, `CLAUDE.md`, MCP server, git hooks, `.gitignore`.

**Level 2 — Autonomous dev loop**

```bash
npm install -g @anthropic-ai/claude-code
gh auth login
```

Open Claude Code in your project, then:

```
/setup      ← run once
/simulate   ← find & fix bugs
/build      ← clear the backlog
/launch     ← ship
```

Or just:

```
/vibeloop   ← does all of the above, continuously
```

---

## `/vibeloop` — zero intervention mode

```
/vibeloop                    # full autonomous run: simulate → build → launch
/vibeloop --skip-launch      # simulate → build only, stop before release
/vibeloop --dry-run          # full run without committing to main or publishing
/vibeloop --max-rounds 5     # cap the build loop at 5 rounds (default: 20)
/vibeloop --sim-count 5      # number of simulated users per cycle (default: 3)
/vibeloop --version 1.2.0    # pin the release version tag
```

Invoke once. Come back to a shipped, tested, tagged release.

---

## All CLI commands

```bash
# Launcher (default command)
codebase                   # detect providers, pick model, start Claude Code
codebase start --provider openrouter --model anthropic/claude-haiku-4-5

# Provider setup
codebase config                              # show keys + effective env vars
codebase config set openrouter-key sk-or-... # store OpenRouter key
codebase config set zai-key <key>            # store z.ai key (GLM models)
codebase config set custom-url https://...   # custom OpenAI-compatible endpoint

# Session history
codebase sessions          # last 7 days: provider, model, project, duration

# AI interface
codebase brief             # full project briefing
codebase brief --slim      # lightweight ~20-line brief
codebase next              # highest-priority open issue
codebase status            # kanban board + milestones
codebase query <path>      # e.g. stack.languages or commands.test

# Issues
codebase issue create "title"
codebase issue close <n> --reason "why"
codebase issue comment <n> --message "text"

# Session management
codebase handoff           # generate HANDOFF.md for session transfer
codebase tokens            # token budget report (A/B/C/D grades)

# Maintenance
codebase scan              # refresh .codebase.json
codebase doctor            # health check (includes TOKEN HEALTH section)
codebase fix               # auto-repair issues found by doctor
codebase setup             # re-wire AI tools + install slash commands
codebase mcp               # start MCP server (stdio)
```

---

## MCP Server

```json
{
  "mcpServers": {
    "codebase": {
      "command": "npx",
      "args": ["codebase", "mcp"]
    }
  }
}
```

Add to `.mcp.json` in your project root. 28 tools including `project_brief` (supports `slim: true`, auto-slims when context is large), `get_next_task`, `get_blockers`, `create_issue`, `close_issue`, `comment_issue`, `update_issue`, `link_commits_to_issue`, `get_issue`, `get_pr`, `get_plan`, `update_plan`, `get_prompt_history`, `token_budget`, `rescan_project`, `refresh_status`, `list_commands`, `list_skills`, `generate_handoff`, `get_codebase`, `query_codebase`, `get_impact_radius`, `get_review_context`, `query_graph`, `rebuild_graph`, `get_dead_code`, `get_cycles`, `get_orphans`.

---

## Team usage

Commit `.codebase.json` and `.claude/commands/`. Every teammate with Claude Code gets the same context and slash commands. The loop is resumable — restart anytime, GitHub tracks state.

---

## Architecture

<p align="center">
  <img src="assets/architecture.svg" alt="codebase architecture" width="800"/>
</p>

→ [Full feature reference with commands → tools → implementation mapping](docs/FEATURES.md)

---

---

## FAQ

**Does it send my code to anyone?**
Scanning and manifest generation runs entirely locally. When you start a session, prompts go to whichever provider you pick: Anthropic directly, OpenRouter, z.ai, or your own custom endpoint. No data goes anywhere until you run Claude commands.

**What if I don't use GitHub?**
Manifest and AI tool wiring work without GitHub. You lose issues, PRs, releases, and labels — core context injection still works.

**My project isn't JavaScript — does it work?**
Yes. 30+ languages, 100+ frameworks detected automatically.

**Will the git hooks slow down my commits?**
No. Scan runs in ~200ms.

**What does "autonomous" mean — will it break my code?**
All AI commits go to `develop`. Nothing reaches `main` until `/launch` passes quality gates.

**What happens when GitHub API goes down?**
Circuit breaker kicks in after 5 failures. Falls back to cached manifest data. Auto-recovers after 60 seconds. You'll see a warning but the loop keeps running.

**Does it scan for leaked secrets?**
Yes. `codebase scan` checks `.env` files and config files for 20+ credential patterns (AWS keys, GitHub tokens, Stripe keys, private keys, etc.). Findings appear as warnings — values are never written to the manifest.

→ [Full how-it-works docs](docs/HOW-IT-WORKS.md)

---

## Contributing

We welcome contributions! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on how to get started, our commit conventions, and the PR process.

Found a security issue? See [SECURITY.md](SECURITY.md) — do not open a public issue.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a full version history.

## Code of Conduct

This project follows a [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you agree to uphold it.

## License

MIT — see [LICENSE](LICENSE) for details.

## About ZySec AI

ZySec AI is a sovereign AI and security company in Abu Dhabi, UAE. We help governments and regulated organisations stay secure and in control as AI, blockchain and quantum change how they work. https://www.zysec.ai

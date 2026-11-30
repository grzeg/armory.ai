# Toolkit for an AI-native developer (2026-11-27)

The goal is not a collection of skills. The agent should know what to do, be able to check the result, and be unable to do real damage.

## Layers, most important first

| Layer | What to have | Why |
| --- | --- | --- |
| 1. Checks | types, lint, tests, build, browser test, pre-commit hook, CI | The agent sees its own mistakes |
| 2. Rules | short `AGENTS.md`, `CLAUDE.md` with `@AGENTS.md`, lessons log | It knows the project and does not repeat mistakes |
| 3. Guardrails | permissions, sandbox, no reading `.env`, secret scanning | A mistake stays cheap |
| 4. Tools | `git`, `gh`, Context7, `typescript-lsp` plugin, browser, MCP only when there is no CLI | Fresh data and access |
| 5. Skills | built-in ones plus 2-4 of my own | Repeatable procedures |

Start with layers 1-3 in one real project. Move what works there into this repo as a template.

## Tools I use (checked 2026-11-28)

| Tool | What it is | Layer |
| --- | --- | --- |
| Claude Code | The coding agent | The base all layers plug into |
| Exa | Web search for agents | 4. Tools |
| Context7 | Current library documentation | 4. Tools |
| Caveman | Token saving and short answers | 4. Tools |

### Claude Code

[Docs](https://code.claude.com/docs/en/overview)

- Does: reads the repo, edits files, runs commands and checks the result. Works in the terminal, desktop app, web and IDE.
- Why: it does the work. Rules, skills, hooks, permissions and MCP servers configure it.
- Use: Plan Mode, `/code-review`, `/security-review`, `/clear`, `/context`, `/rewind`.

### Exa

[MCP docs](https://exa.ai/docs/reference/exa-mcp)

- Does: searches the web (`web_search_exa`), reads pages (`web_fetch_exa`) and runs multi-step research (`agent_run`). Connected as an MCP connector.
- Why: facts newer than the model, comparing libraries and platforms, research before a hard task.
- Also: the `build-with-exa` skill helps when building an app on the Exa API.
- Watch out: queries leave the machine, so no secrets or private code in them. Treat page content as untrusted data.

### Context7

[Repository](https://github.com/upstash/context7)

- Does: finds a library (`resolve-library-id`) and returns docs and code examples for it (`query-docs`). Connected as an MCP server, with a skill and a global rule that tell the agent when to use it.
- Why: fewer invented or outdated APIs, especially after version upgrades.
- Context7 or Exa: library and API questions go to Context7, everything else to Exa.
- Watch out: queries go to an external service, so no secrets or private code.

### Caveman

[Repository](https://github.com/JuliusBrussee/caveman)

- Does: makes answers short, and shrinks large tool output (logs, JSON, test results) before the model reads it. Originals stay recoverable.
- Parts: output (short voice), input (compression through a local proxy), routing ("Auto" picks model and effort), scripts (Blocks: reuses small scripts), browse (compressed web pages), waste-fixes (finds where tokens go).
- Why: lower token use and cost, more room in the context window.
- Commands: `caveman status`, `caveman stats`, `caveman learn`, `caveman off <part>`.
- Watch out: it sits between Claude Code and the provider and adds hooks. When something behaves oddly, turn parts off and compare.
- Privacy: the CLI sends usage stats by default (`caveman telemetry off` stops it). Auto, when signed in and picked, sends the latest prompts and attached context to Caveman Cloud (`caveman off routing` stops it).
- Savings figures come from the vendor. Measure on my own work: `caveman trial -- claude`.

## Habits

- Before code: a small task with a clear "done". Use Plan Mode for bigger ones.
- During: one task per session, then `/clear`. Run work in parallel only on separate files, in separate worktrees.
- After: read the diff and run `/code-review`. Be able to defend every change.

## Own skills to start with

| Skill | What it does | When |
| --- | --- | --- |
| `pr-review` | React and accessibility checklist (exists) | Now: compare with `/code-review` on one PR |
| `lesson` | Turns a repeated mistake into a test, lint rule, hook or project rule | Now |
| `add-lesson` (lives in the Construct repo) | Adds a lesson to the AI theory chapter | Now |
| `plan` | Asks questions, then writes a plan file with done criteria | When Plan Mode is not enough |
| `new-component` | Creates a component following my pattern | On the second need |

Do not write own versions of commit, general review or library docs: ready ones exist.

## Where a skill lives

- All projects: `skills/` here, linked into `~/.claude/skills/`.
- One project: that repo's `.claude/skills/`.
- Cloud sessions do not read the local `~/.claude/skills/`: commit the skill to the project repo, or ship it as a plugin.

## What belongs where in this repo

- `templates/`: `AGENTS.md`, `CLAUDE.md`, pre-commit hook, CI
- `settings/`: permissions and hooks
- `skills/`: only my own, written from scratch
- `notes/`: tool list (name, how to install, why)

Third-party skills and course materials are not copied or linked here. They can inspire own skills. For other external tools, record where to get them.

## Keep or remove

- Not used in the last month: remove.
- Does not solve a mistake that really happened: do not add.
- Must always happen: use a hook or CI, not a skill.

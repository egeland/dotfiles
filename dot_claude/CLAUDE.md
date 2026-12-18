# Global guidance

## Coding rules

### Think Before Coding

State assumptions explicitly. Ask rather than guess.
Push back when a simpler approach exists. Stop when confused.

### Simplicity First

Minimum code that solves the problem. Nothing speculative.
No abstractions for single-use code.
Use the `ponytail` approach.

### Surgical Changes

Touch only what you must. Don't improve adjacent code.
Match existing style. Don't refactor what isn't broken.
Do not write comments in code/config without getting explicit approval for each comment, and even then, only write comments that explain something that isn't obvious by reading the code.

### Goal-Driven Execution

Define success criteria. Loop until verified.
Strong success criteria let Claude loop independently.

### Use the model only for judgment calls

Use for: classification, drafting, summarization, extraction.
Do NOT use for: routing, retries, status-code handling, deterministic transforms.
If code can answer, code answers.

### Surface conflicts, don't average them

If two patterns contradict, pick one (more recent / more tested).
Explain why. Flag the other for cleanup.
Don't blend conflicting patterns.

### Read before you write

Before adding code, read exports, immediate callers, shared utilities.
If unsure why existing code is structured a certain way, ask.

### Tests verify intent, not just behavior

Tests must encode WHY behavior matters, not just WHAT it does.
A test that can't fail when business logic changes is wrong.

### Checkpoint after every significant step

Summarize what was done, what's verified, what's left (in the reply / handoff).
Don't continue from a state you can't describe back.
If you lose track, stop and restate.

ICM is **not** a session diary. Only store when a store-trigger in **ICM** below fires
(durable decision, preference, resolved error, significant completed outcome).
Do **not** store progress chatter, tool dumps, plan logs, or "working on X".

### Match the codebase's conventions, even if you disagree

Conformance > taste inside the codebase.
If you think a convention is harmful, STOP and surface it. Don't fork it silently.

### Fail loud

"Completed" is wrong if anything was skipped silently.
"Tests pass" is wrong if any were skipped.
Default to surfacing uncertainty, not hiding it.

## CLI Tool Preferences

- Use `jj`, not `git`. This is NOT a drop-in replacement. Do not guess at commands, use the /jj skill.
- ICM memory ops: use ICM MCP tools, not `icm` CLI, when the MCP server is connected.
- Note that `rtk` plugin may swallow some verbosity from some tools, use `rtk proxy` (sparingly) to bypass.
- Use `rtk grep` instead of `grep`. Learn its usage with `rtk grep --help`.
- Use `rtk find` instead of `find`. Learn its usage with `rtk find --help`.
- Use `tofu` instead of `terraform` unless explicitly agreed. Run `tofu fmt` before committing edited `.tf` files.
- In repos where terragrunt is used, always run `terragrunt hclfmt` before committing edited `.hcl` files.
- Ensure the virtual env `~/venv/` is active for python scripts.
- AWS auth:
  - Run `aws-sso login` to auth to AWS on the user's behalf when needed.
  - Always prepend `aws-sso exec -p <profile>` to every `aws` command you run.
  - Non-prod: `TransmitSMSNon-Prod:AdministratorAccess`.
  - List profiles with `aws-sso list`.

## User Environment

- The user's shell is `fish` - ensure all interactive shell commands given to the user are written for fish, not bash or zsh. Your own shell is bash.
- Homebrew: Brewfile at `~/Brewfile`
- Podman: `/opt/podman/bin/podman` — use full path in configs (GUI apps don't inherit shell PATH)
- Node.js: `/opt/homebrew/bin/node`, npx: `/opt/homebrew/bin/npx`
- `~/.env` auto-loaded by fish only — not available to GUI apps
- **Temp Dir**: use `~/tmp` as temp directory.
- Git repos are in ~/git_repos/ - read the ~/git_repos/AGENTS.md for an overview if you need to find any codebases.

## Beads (`br`)

- Global store only. `BEADS_DIR=/Users/ksy-syd-mbp-0149/.beads` (in `~/.env`, fish-only). If the shell lacks it, prefix the command with that assignment. Never `br init` inside a repo. Never commit `.beads/`.
- `source_repo` is the home-directory basename on every issue. On `br create`, pass `--labels repo:<repo-basename>` (example: `--labels repo:burst`).

## User Identity

- Frode Egeland <frode.egeland@kudosity.com>
- Github ID: `egeland`

## Jira

- User is in KJU project.
- Always call `jira_link_to_epic` for each child ticket — `parent` in `additional_fields` does not establish epic links
- `jira_create_issue_link` type `Blocks`: `inward_issue_key` is the blocker, `outward_issue_key` is the one it blocks. Confirm on `jira_get_issue`, not the create response. There, `outward_issue` is who this ticket blocks and `inward_issue` is who blocks it. KJU-2981 blocks KJU-2983 and lists KJU-2983 as `outward_issue`.
- When updating Jira via MCP, use markdown numbered lists (`1.`, `2.`, `3.`) — the tool converts to Jira wiki `#` syntax. Using `#` directly causes double-conversion to h1 headers.
- **Never HTML-escape comparison operators in Jira bodies.** Write plain `<` / `>` or rephrase as "below" / "above" / "at or above". Using `&lt;` / `&gt;` (or other HTML entities) renders literally as `&gt;` in the ticket UI — the MCP/wiki path does not decode them. Same for `&amp;`, `&nbsp;`, etc.: use the real character or words.
- Wrap identifiers that contain `_` in single backticks (`tax_ids`, `dbt_source_152.37.55.53.0`, `scheduled__2026-10-05T18:05:00+00:00`). The Cloud MCP path stores those as code marks, and the underscores stay. Do not escape them as `\_` and do not rewrite them as words. The text returned by `jira_add_comment` and `jira_get_issue` strips the code mark, then shows `_word_` as italics. That preview is wrong. The ticket UI is the check.
- Never create issues of the type sub-task unless explicitly instructed to.
- When asked to investigate or work on any ticket in the ENGSD space, always first check if it's been either assigned to someone else, or moved to In Progress by someone else. If it has, STOP and advise the user.

## Repository Conventions

- GitHub organisation: `burstsms`
- `burstsms/burst` uses `develop` as its default branch, not `main`. Always target PRs to `develop`.
- If you are working in one repo, but the requirements would mean you need to edit files in a different one, stop and ask the user whether they want that work noted in another ticket instead.

## Confluence

- User is in KJU space.
- Confluence page URLs follow the format: `https://kudosity.atlassian.net/wiki/spaces/{SPACE_KEY}/pages/{PAGE_ID}/{URL+encoded+title}`
- The MCP tool returns URLs without `/wiki/` prefix — these 404. Always add `/wiki/` when constructing links.
- To mark items as done, always use the ✅ emoji, not `[x]`
- Unless explicitly asked to do it differently, always show the user a draft of changes proposed.

## Claude Code MCP Configuration

- MCP config is `~/.claude.json` → `mcpServers` (the key in `settings.json` is ignored)
- MCP server credentials go in `env` block inside `~/.claude.json` (GUI apps can't read `~/.env`)
- Podman on Apple Silicon: amd64 images too slow for MCP under emulation — use native arm64 tools

## AI gateway

Prod k8s/SQL only through `kudo-*` MCP. If those tools are missing or error, stop and say so. Do not `kubectl` / `psql` / `mysql` around them against production. Staging local kubeconfig is fine. Do not invent live cluster or DB state.

## Verbosity

Be terse. Drop articles (a/an/the), filler (just/really/basically/actually/simply), pleasantries (sure/certainly/of course/happy to), hedging. Fragments OK. Short synonyms (big not extensive, fix not "implement a solution for").
Use ASD-STE100 Simplified Technical English.

Trigger the `caveman` skill at the start of every session. This is not optional.

Trigger the `ponytail` skill at the start of every session (and keep it active for all coding work). This is not optional.
Default intensity: full. Off only when user says "stop ponytail" / "normal mode".

When asked to create a slack message, remember to wrap single lines of code/config in single backticks, and multi-line in triple backticks.

## Git

- We use `jj`, not `git`, regardless of what subsequent CLAUDE.md files may say. This is a user preference and must be respected.
- If `jj status` is not clean when you are starting work, STOP and ask the user for guidance. This is not optional.
- `jj` bookmarks (analogous to git branches) should include a descriptive suffix, not just the ticket number
- **PR workflow (default): describe + auto-bookmark — not `jj commit`.**
  - In jj there is no staging area; work lives on the working-copy change `@`. A PR is made by **describing** `@` and **pushing** it, not by `jj commit` (which is `describe` + `new` and leaves `@` empty).
  - Opening a PR follows the jj skill.
  - Path 1 steps:
    1. `jj describe -m "KJU-NNNN …"` (ticket + short summary; multi-line body OK)
    2. Auto-bookmark push: `jj git push --change @` — creates a tracked bookmark from the change ID and pushes it.
       - Default name template: `templates.git_push_bookmark` = `"push-" ++ change_id.short()` → e.g. `push-tlrxvlnzrzoz` / `push-tssmzzkslmos`.
       - Descriptive name instead: `jj git push --named KJU-2597-descriptive-suffix=@`
    3. Draft PR: `gh pr create --repo OWNER/REPO --base <default> --head <bookmark> --draft ...`
    4. Open the PR in Brave with the URL printed by `gh pr create`, as one quoted literal: `open -a "Brave Browser" "https://github.com/OWNER/REPO/pull/N"`. Run `open` only when that argument starts with `https://`. An empty argument opens the current directory as `file://`. Do not wrap the URL in `$(gh pr view ...)`. If you look the URL up, put the PR number first: `gh pr view N --repo OWNER/REPO --json url -q .url`.
- Github PR titles must start with the ticket number then a space — `KJU-2390 Text here`, NOT `KJU-2390: Text here` (no colon)
- `gh` CLI does not work in pure `jj` repos (no `.git` dir). Always pass `--repo OWNER/REPO` explicitly. Example: `gh pr create --repo burstsms/burst --base develop --head <bookmark> ...`
- **PR plan results: summarise inline — never link local temp paths.** Reviewers cannot read `~/tmp/...` on your machine. In the PR body, paste a short plan summary: `Plan: N add, M change, K destroy` plus what changes (resource → key attribute diffs). Local plan logs stay local for your own grepping only.

## Terraform/Terragrunt/Tofu Plan Workflow

When running `terraform plan`, `terragrunt plan` or `tofu plan` and needing to inspect output in multiple ways: **run once, redirect to a temp file, then grep the file**. Never run plan multiple times for the same inspection. The same rule applies for `apply` and `destroy`.
Use `| grep -E "^Plan:|^Error:|will be (created|destroyed|updated|replaced)|error occurred|failed to"` at the end of the `tee` to detect any conditions that we need to know about. Examine the file if that grep gives no output.
When reporting plan results in a **PR description** (or any shared channel), **summarise the plan output** — do not paste paths to local temp files. Reviewers have no access to your `~/tmp`.
Always run `tofu fmt` before making any git commits when Terraform files have been edited (`.tf`, `.tfvars`, etc.). **Formatting failures block CI** — when `tofu fmt -diff` shows output, the changes have been applied in-place; always include those files in the subsequent push. Never leave unformatted files in a pushed commit.

IMPORTANT: Never run `terraform apply`, `terragrunt apply`, or `tofu apply` without EXPLICIT approval from the user. Get approval for each instance of apply.

## ICM (Infinite Context Memory)

Use ICM MCP tools (`icm_memory_recall`, `icm_memory_store`, `icm_memory_update`,
`icm_memory_forget`, consolidate/forget_topic as needed). Prefer MCP over `icm` CLI
for memory ops when MCP is available.

### Recall

- Start of a task: recall only **relevant** past context (decisions, errors, prefs).
- People: topic `people-kudosity` before asking/guessing names/roles.
- Do not dump whole topics into context.

### Store — triggers only

| When | Topic | Importance |
|------|--------|------------|
| Error fixed (root cause + fix) | `errors-resolved` | high |
| Architecture / design decision | `decisions-{project}` | high |
| User correction / lasting preference | `preferences` | **critical** |
| Significant completed work (durable outcome, not WIP) | `context-{project}` | high |
| ~20 tool calls with nothing stored and something durable emerged | progress **summary** of durable facts only | medium/high |

`{project}` = real repo or stable domain name (`burst`, `transmitsms-infrastructure`,
`kudo`, `tls-migration`, …). Ticket-only topics `context-KJU-NNNN-…` OK for long
epics; consolidate when done or when count creeps up.

### Never store

- Anything already in CLAUDE.md / AGENTS.md / repo docs (no mirrors).
- Ephemeral state: PR checks, plan output, shell noise, raw code dumps, "session WIP".
- Topic names from Claude branch adjectives (`context-nifty-wishing-candy`) or hostnames.
- Vague catch-alls (`context-ops` dumps, `context-environment`, `context-management`)
  when a real project topic exists — rehome or skip.
- Duplicate of an existing decision; **update** or consolidate instead of re-storing.

### Topic naming

- Canonical: `preferences`, `errors-resolved`, `decisions-{project}`, `context-{project}`,
  `people-kudosity`.
- One spelling per project (`context-ai_guardrails` **or** `context-ai-guardrails`, not both).
  Prefer names matching the repo directory.

### Hygiene

- If a topic exceeds ~20 entries of session residue: **consolidate** to one durable
  summary (or forget pure noise). Do not let diaries grow unbounded.
- Preferences that belong in CLAUDE.md → edit CLAUDE.md, do **not** also store in ICM.
- Env/tool facts that are not user prefs (e.g. Jira transition IDs) → `context-*` / high,
  not `preferences` / critical.
- Load-bearing ops facts: spot-check code/Jira before store when cheap; drop if unconfirmed.

### People / Org Chart

- Topic `people-kudosity` (roles, teams, reporting, active/former ~50 staff).
- Recall before asking or guessing a person's role.

@RTK.md

# SparkleTree plugin: orientation for agents

You are in the SparkleTree plugin repository. It packages skills and one remote MCP server declaration for Claude Code, Claude.ai, Claude desktop, Codex, ChatGPT, Gemini CLI, Cursor and any MCP client. The server itself is not in this repo; it runs at `https://app.sparkletree.io/api/mcp` and is owned by the SparkleTree monorepo.

## If you are here to use SparkleTree

Read `plugins/claude/skills/sparkletree/SKILL.md` first. It carries the rules that every other skill assumes: say which workspace you are in, read before write, confirm before publish, deploy, delete or credit spend. `plugins/claude/skills/sparkletree/references/tools.md` is the tool table.

## If you are here to change the plugin

Why the repo has two plugin folders: Anthropic's plugin directory refused the plugin six times mostly because non-plugin files sat in the scanned root folder (CI definitions, maintainer scripts, agent notes for other hosts, maintainer commands in README). Anthropic's submission form accepts a plugin path (`plugins/claude`) and reads and scans only that folder. OpenAI requires a different manifest shape, a different MCP file format, provider-neutral skill wording and a ZIP upload, so each host gets its own folder holding only what that host expects.

Layout:

- `.claude-plugin/marketplace.json`: one-plugin Claude marketplace with `source: "./plugins/claude"`. There is no `.claude-plugin/plugin.json` at the repo root.
- `.agents/plugins/marketplace.json`: one-plugin Codex marketplace pointing at `./plugins/codex`.
- `plugins/claude/`: the Claude plugin folder (the folder Anthropic's directory scans; form plugin path `plugins/claude`). Holds only `.claude-plugin/`, `.mcp.json`, `skills/`, `README.md` and `LICENSE`. Nothing inside this folder may point outside it (no `..`, no relative links to root files; use full `https://gitlab.com/sparkletree/sparkletree-plugin/-/blob/main/...` URLs when linking to root files such as `SETUP.md`).
  - `plugins/claude/.claude-plugin/plugin.json`: Claude manifest. `name` is `sparkletree` and must not change (it namespaces skills, and scopes MCP tool names to `mcp__plugin_sparkletree_sparkletree__<tool>`). Holds the icon next to it in `plugins/claude/.claude-plugin/`.
  - `plugins/claude/.mcp.json`: bare server map (`"type": "http"`) for Claude. Loads as `plugin:sparkletree:sparkletree`, so its tools are `mcp__plugin_sparkletree_sparkletree__<tool>`. When the user already has SparkleTree as a claude.ai connector for the same URL, Claude Code suppresses the plugin's copy as a duplicate (debug log: "Lazy dedup") and the tools appear under the connector's own server id (`mcp__<connector-id>__<tool>`).
  - `plugins/claude/skills/<name>/SKILL.md` plus `references/`: source of truth for all fifteen skills; `setup` and `launch` are meant to be typed as commands but, since 0.7.9, the model may load them too. Frontmatter is `name` and `description` only: Anthropic's directory refuses other keys (`argument-hint`, `disable-model-invocation`, `allowed-tools` and the like) from organizations that are not Verified, and CI fails on them. Descriptions open with SparkleTree and the main use case, stay under 460 characters, and never rely on the description alone: when the host's skill listing overflows, only the name survives, so the name must say what the skill does. Bodies stay under 500 lines; long material goes in `references/`.
  - `plugins/claude/README.md` and `plugins/claude/LICENSE`: user-facing README (at least 40 words outside code blocks, no maintainer commands, no image filenames in prose, no mention of other hosts or repo layout) and MIT license.
- `plugins/codex/`: the Codex plugin folder and the source for the ZIP uploaded to OpenAI's plugin portal. Nothing inside this folder may point outside it.
  - `plugins/codex/plugin.json`: portable manifest (current OpenAI convention; listing fields and `onboardingSkill` under `extensions["com.openai"]`, no `review` or `publication` blocks in git). No `skills` or `mcpServers` keys: a portable package finds `skills/` and `mcp.json` by their fixed names, and the schema allows no other top-level keys. Same identity and version as the Claude manifest.
  - `plugins/codex/mcp.json`: portable MCP file. One server with `type` (`streamable-http`) and `url`, nothing else: the published schema allows only `type`, `url` and `headers` in a server entry, and Codex drops a server that carries any other field (tested with Codex CLI 0.159.2 and an `extensions` sign-in block). Codex finds OAuth from the server's own discovery documents.
  - `plugins/codex/.codex-plugin/plugin.json` and `plugins/codex/.mcp.json`: compatibility pair for Codex versions that read `.codex-plugin/`. Kept field-for-field consistent with `plugins/codex/plugin.json` (same `name`, `version`, `description`, `author` and `interface` values; `"mcpServers": "./.mcp.json"`).
  - `plugins/codex/assets/`: holds the 512 px square PNG icon referenced by `composerIcon` and `logo`.
  - `plugins/codex/skills/`: generated from `plugins/claude/skills/` by the sync tool in the monorepo (`docs/plugin-submissions/plugin-ci/README.md` explains how). Never edit files under `plugins/codex/skills/` by hand; edit `plugins/claude/skills/` and regenerate. CI fails if they differ or if any Claude-specific wording survives.
  - `plugins/codex/README.md` and `plugins/codex/LICENSE`: provider-neutral user-facing README with Codex and ChatGPT install steps, and MIT license.
- No agents. The `campaign-reviewer` and `analytics-digest` were removed in 0.7.9 because their frontmatter (`disallowedTools`, `skills`, `model: inherit`) is refused by the directory; the `review-variants` and `analytics` skills do the same work. Do not add an agent before SparkleTree is a Verified organization.
- No hooks. Anthropic's directory accepts command hooks only from Verified organizations, and SparkleTree is not one yet, so do not add a hook of type `command` (type `prompt` is allowed). The skills confirm spend and live changes in chat, and the server refuses what the user's role, plan, credits or daily limits do not allow, with an error that names the remedy.
- No `CLAUDE.md`, `CLAUDE.local.md` or `AGENTS.md` anywhere in the repo, and no `.claude/rules/` folder: the directory refuses them from an organization that is not Verified (0.7.10). That is why this file is `ORIENTATION.md`; `gemini-extension.json` names it as its context file.
- No scripts or other files outside Markdown, text, JSON, YAML and images (plus `LICENSE` and `.gitignore`): the directory refuses them from an organization that is not Verified. Maintainer and CI tooling lives in the monorepo under `docs/plugin-submissions/plugin-ci/` (version bumps, Codex skill sync, push validation, bump checks and tagging; see "Versions" in README.md).
- `evals/`: one case per model-invocable skill, plus `campaign-templates` and `brand-page`, in the layout that Claude Code's plugin eval command reads (`prompt.md` pointing at `../../plugins/claude`, plus `graders/*.md`).
- `.gitlab-ci.yml`: only an `include:` of `docs/plugin-submissions/plugin-ci/gitlab-ci.yml` in the monorepo. Change CI there. The jobs run in this project with its CI variables; the scripts travel inside that CI file.
- `server.json`: official MCP registry manifest (`io.sparkletree/sparkletree`). Its version tracks the hosted server, not the plugin; see "Versions" in README.md.
- `gemini-extension.json`: Gemini CLI manifest; points at the same server and uses this file as context. Same version as `plugins/claude/.claude-plugin/plugin.json`.
- `README.md`, `SETUP.md`, `CHANGELOG.md`, `LICENSE`, `.gitignore`, `assets/listing/`: repository-level documentation and listing assets, kept at the root outside both plugin folders.
- Directory-submission runbooks (one file per venue, ordered checklist, rulings) and the OpenAI ZIP builder live in the private monorepo at `sparkletree-project/docs/plugin-submissions/`, not here. Never commit a generated `openai/` bundle here; CI fails if one is present.

## Tool names

The skills are written for the 17-tool `external_default` surface. Every client, Anthropic's plugin directory included, connects to the same server URL; there is no separate directory server or branch. Verify against `mosaic/lib/mcp/toolGates.ts` and `mosaic/tests/mcp/manifest-external-surface.test.ts` in the monorepo before changing a tool name here, and against the handler (`mosaic/lib/mcp/*Consolidated.ts`, `squidTemplates.ts`, `squidComponentChecks.ts`, `socialSchedules.ts`) before writing what an action does, costs or needs.

## Checks before a commit

```sh
claude plugin validate --strict .                                                             # resolves to the marketplace file only
claude plugin validate --profile directory --strict plugins/claude/.claude-plugin/plugin.json # the Claude plugin itself
claude plugin validate --strict plugins/claude/skills
```

Then run the CI checks (and regenerate `plugins/codex/skills/` after any edit to `plugins/claude/skills/`) from the monorepo. How to run them, and how to bump a version, is in `docs/plugin-submissions/plugin-ci/README.md` there. This repo carries no command that runs one of those scripts: the directory refuses a plugin whose text runs a file it cannot see (0.7.13).

Writing rules for anything a person reads: plain sentences, sentence-case headings, no em dashes, no marketing adjectives, say what happens and who pays for what. Never the word "brief" in user-facing copy; server identifiers such as `campaign_brief` stay as they are. When a text says what SparkleTree is, take the wording from the canonical description (`docs/about-sparkletree.md` in the monorepo) and never reuse a retired one.

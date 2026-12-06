# SparkleTree plugin: orientation for agents

You are in the SparkleTree plugin repository. It packages skills and one remote MCP server declaration for Claude Code, Codex, ChatGPT, Gemini CLI, Cursor and any MCP client. The server itself is not in this repo; it runs at `https://app.sparkletree.io/api/mcp` and is owned by the SparkleTree monorepo.

## If you are here to use SparkleTree

Read `skills/sparkletree/SKILL.md` first. It carries the rules that every other skill assumes: read `mosaic://capabilities`, read before write, confirm before publish, deploy, delete or credit spend. `skills/sparkletree/references/tools.md` is the tool table.

## If you are here to change the plugin

Layout (only `plugin.json` and `marketplace.json` live in `.claude-plugin/`; everything else sits at the root):

- `.claude-plugin/plugin.json`: manifest. `name` is `sparkletree` and must not change (it namespaces skills, and scopes MCP tool names to `mcp__plugin_sparkletree_sparkletree__<tool>`).
- `.claude-plugin/marketplace.json`: one-plugin marketplace with `source: "./"`.
- `.codex-plugin/plugin.json`: Codex manifest. Same identity and version as `.claude-plugin/plugin.json`, plus the `interface` block the OpenAI portal reads (display name, category, links). `interface.composerIcon` and `interface.logo` name the same file that `.claude-plugin/plugin.json` names as `icon`; without them ChatGPT desktop and Codex show a generated icon for a plugin added from a marketplace or the repository. The OpenAI portal listing still takes its own logo upload. Paths are relative and start with `./`; `skills` and `mcpServers` point at the same files Claude Code uses.
- `.mcp.json`: the remote server. Loads as `plugin:sparkletree:sparkletree`, so its tools are `mcp__plugin_sparkletree_sparkletree__<tool>`. When the user already has SparkleTree as a claude.ai connector for the same URL, Claude Code suppresses the plugin's copy as a duplicate (debug log: "Lazy dedup") and the tools appear under the connector's own server id (`mcp__<connector-id>__<tool>`).
- `skills/<name>/SKILL.md` plus `references/`: fifteen skills; `setup` and `launch` are meant to be typed as commands but, since 0.7.9, the model may load them too. Frontmatter is `name` and `description` only: Anthropic's directory refuses other keys (`argument-hint`, `disable-model-invocation`, `allowed-tools` and the like) from organizations that are not Verified, and `ci-validate.sh` fails on them. Descriptions open with SparkleTree and the main use case, stay under 460 characters, and never rely on the description alone: when the host's skill listing overflows, only the name survives, so the name must say what the skill does. Bodies stay under 500 lines; long material goes in `references/`.
- No agents. The `campaign-reviewer` and `analytics-digest` were removed in 0.7.9 because their frontmatter (`disallowedTools`, `skills`, `model: inherit`) is refused by the directory; the `review-variants` and `analytics` skills do the same work. Do not add an agent before SparkleTree is a Verified organization.
- No hooks. Anthropic's directory accepts command hooks only from Verified organizations, and SparkleTree is not one yet, so do not add a hook of type `command` (type `prompt` is allowed). The skills confirm spend and live changes in chat, and the server refuses what the user's role, plan, credits or daily limits do not allow, with an error that names the remedy.
- No `CLAUDE.md`, `CLAUDE.local.md` or `AGENTS.md` anywhere in the repo, and no `.claude/rules/` folder: the directory refuses them from an organization that is not Verified (0.7.10). That is why this file is `ORIENTATION.md`; `gemini-extension.json` names it as its context file.
- No scripts or other files outside Markdown, text, JSON, YAML and images (plus `LICENSE` and `.gitignore`): the directory refuses them from an organization that is not Verified. Maintainer and CI tooling lives in the monorepo at `docs/plugin-submissions/plugin-ci/scripts/` (`bump-version.sh` moves a version, `ci-validate.sh` and `ci-check-bump.sh` are the push checks, `ci-tag.sh` tags on main, `test-ci-check-bump.sh` checks which changes need a bump; see "Versions" in README.md).
- `evals/`: one case per model-invocable skill, plus `squid-templates` and `brand-page`, in the layout that Claude Code's plugin eval command reads (`prompt.md` + `graders/*.md`).
- `.gitlab-ci.yml`: only an `include:` of `docs/plugin-submissions/plugin-ci/gitlab-ci.yml` in the monorepo. Change CI there. The jobs run in this project with its CI variables; the scripts travel inside that CI file. The definition stays out of this repo because the directory validator reads every file here as plugin content and holds the listing over the registry signing key and tool downloads.
- `server.json`: official MCP registry manifest (`io.sparkletree/sparkletree`). Its version tracks the hosted server, not the plugin; see "Versions" in README.md.
- `gemini-extension.json`: Gemini CLI manifest; points at the same server and uses this file as context. Same version as `.claude-plugin/plugin.json`.
- Directory-submission runbooks (one file per venue, ordered checklist, rulings) live in the private monorepo at `sparkletree-project/docs/plugin-submissions/`, not here. Nothing is submitted by agents without the rulings named there.
- The OpenAI submission bundle is built outside this repo, by `docs/plugin-submissions/build-openai-bundle.sh` in the monorepo, from a checkout of this repo. Never commit a bundle here: it contains a nested `.claude-plugin/plugin.json`, which makes the claude.ai and Claude desktop marketplace importer reject the plugin, and Anthropic's directory validator holds any file here that names that path. `ci-validate.sh` fails if an `openai/` folder is present.

## Tool names

The skills are written for the 17-tool `external_default` surface. Every client, Anthropic's plugin directory included, connects to the same server URL; there is no separate directory server or branch. Verify against `mosaic/lib/mcp/toolGates.ts` and `mosaic/tests/mcp/manifest-external-surface.test.ts` in the monorepo before changing a tool name here, and against the handler (`mosaic/lib/mcp/*Consolidated.ts`, `squidTemplates.ts`, `squidComponentChecks.ts`, `socialSchedules.ts`) before writing what an action does, costs or needs.

## Checks before a commit

```sh
claude plugin validate --strict .                            # resolves to the marketplace file only
claude plugin validate --strict .claude-plugin/plugin.json   # the plugin itself
claude plugin validate --strict skills
```

Then run the CI checks from the monorepo. How to run them, and how to bump a version, is in `docs/plugin-submissions/plugin-ci/README.md` there. This repo carries no command that runs one of those scripts: the directory refuses a plugin whose text runs a file it cannot see (0.7.13).

Writing rules for anything a person reads: plain sentences, sentence-case headings, no em dashes, no marketing adjectives, say what happens and who pays for what. Never the word "brief" in user-facing copy; server identifiers such as `campaign_brief` stay as they are. When a text says what SparkleTree is, take the wording from the canonical description (`docs/about-sparkletree.md` in the monorepo) and never reuse a retired one.

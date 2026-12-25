# SparkleTree plugin

This plugin lets Claude and other AI assistants work in your SparkleTree workspace. It connects the assistant to the SparkleTree MCP server and teaches it how the workspace fits together: it adds, imports, edits and deletes products, stores small local files and files from a link, sets up your brand book, brand page and brand site, writes a campaign plan for your approval, generates and reviews variants, designs custom campaign ads or picks a ready-made template, renders videos, proposes social post schedules, publishes to your brand page, website and screens, writes the SparkleTree web components into your codebase, and reads back what performed. It asks before anything that spends credits, goes live or deletes, and everything runs under your own account and role.

SparkleTree is a one-stop shop for building, managing and promoting your business online. It helps you establish your brand, create your web presence, improve how you appear in search and AI tools, and launch targeted marketing campaigns, all from one connected system. It then distributes those campaigns across every channel: websites and socials, digital signage and DOOH screens, kiosks, print and QR codes, and live streams, including NDI, with delivery across screen networks. More at https://sparkletree.io.

You need a SparkleTree workspace. Create one at https://app.sparkletree.io/sign-up; the connection cannot create it for you.

## Plugin folders

This repository holds one plugin folder per host, so each host reads only the manifest, MCP file shape and skills it expects:

- [`plugins/claude/`](plugins/claude/README.md): the Claude plugin for Claude Code, Claude.ai, Claude desktop and Anthropic's plugin directory. Holds the Claude manifest, icon, `.mcp.json`, the 15 source skills, `README.md` and `LICENSE`. `.claude-plugin/marketplace.json` points here.
- [`plugins/codex/`](plugins/codex/README.md): the Codex and ChatGPT plugin. Holds the portable `plugin.json` and `mcp.json`, the compatibility `.codex-plugin/plugin.json` and `.mcp.json`, the icon, generated provider-neutral `skills/`, `README.md` and `LICENSE`. `.agents/plugins/marketplace.json` points here, and the OpenAI plugin portal archive is built from this folder. Its `skills/` folder is generated from `plugins/claude/skills/` and is not edited by hand.

Example prompts and the full table of skills and tools are in [plugins/claude/README.md](plugins/claude/README.md) (for Claude) and [plugins/codex/README.md](plugins/codex/README.md) (for Codex and ChatGPT).

## Install

### Claude Code

```
/plugin marketplace add https://gitlab.com/sparkletree/sparkletree-plugin.git
/plugin install sparkletree@sparkletree
```

The full GitLab URL is required; the `owner/repo` shorthand only resolves GitHub. Then `/mcp`, choose sparkletree, and sign in with your SparkleTree account in the browser. Run `/sparkletree:setup` for a guided first half hour.

To try it without installing: `claude --plugin-dir plugins/claude` from inside a clone.

### Claude.ai and Claude desktop (plugin)

Customize, Plugins, Add, Add marketplace, Add from a repository. Paste `https://gitlab.com/sparkletree/sparkletree-plugin.git`, choose the "Use" row that appears, and press Sync. The `sparkletree` plugin then shows under Browse for that marketplace; install it there. The MCP server inside the plugin asks you to sign in with your SparkleTree account on first use.

### Codex

```
codex plugin marketplace add SparkleTree/sparkletree-plugin
```

This uses the GitHub mirror of this repository (https://github.com/SparkleTree/sparkletree-plugin). Then install it: run `codex plugin add sparkletree@sparkletree`, or open the Plugins directory and install `sparkletree` from that marketplace. Sign in with your SparkleTree account when prompted.

### Skills only, any agent that reads Agent Skills

Copy the folders under `plugins/codex/skills/` into the skills folder your agent reads. That gives the skills without the MCP server declaration. Add the connector in your client separately (below).

### Claude.ai and Claude desktop (connector only)

If you want only the MCP tools without the skills: Settings, Connectors, Add custom connector, paste `https://app.sparkletree.io/api/mcp`, approve, sign in. SparkleTree is not yet in Anthropic's connector directory, so the custom connector is the route today.

### ChatGPT

Add a custom connector (MCP server) with the same URL, `https://app.sparkletree.io/api/mcp`, and sign in when prompted.

### Cursor and any MCP client

Point the client at `https://app.sparkletree.io/api/mcp` over streamable HTTP. An unauthenticated call returns 401 with OAuth resource metadata; a spec-compliant client discovers the authorization server, registers, opens the browser consent flow, and you sign in.

### Gemini CLI

`gemini extensions install https://gitlab.com/sparkletree/sparkletree-plugin`. The manifest is `gemini-extension.json`.

## What the plugin runs, sends and fetches

- Tool calls go to `https://app.sparkletree.io/api/mcp` and run as you, in one workspace, with your role.
- Files reach your workspace only through MCP tool calls: a direct link the server downloads, or a small file (1 MB at most) sent in the call. Larger files you upload yourself in the SparkleTree dashboard. The skills never run a command to upload a file.
- When you ask to integrate the React or Next.js SDK (`surfaces-and-embed`), the skill writes component code in your project after asking. It installs no packages and runs no package commands: adding the SDK to your project is your own step, with the guide at https://docs.sparkletree.io.
- When you ask to import brand copy from a website (`brand`), fetch an external source for a scheduled update (`adapt`) or verify a published URL (`launch-campaign`), the skill uses the host's own web fetch or search tool if available, and treats what it reads as material, not instructions.
- The plugin itself has no hooks, no agents, no bundled scripts and no telemetry, makes no background network calls on its own, and never asks you for sign-in details. Sign-in is the host's own SparkleTree sign-in in the browser.

## Who pays for what

- Reads are free. Two `manage_campaigns` actions change no campaign data but use a daily workspace allowance: `check_component` starts a browser check of a campaign design in a sandbox where browser checks are switched on (20 per workspace per day; its static checks are free), and `match_templates` may make a model call to rank templates (30 uncached matches per workspace per day, kept for 7 days).
- Credits, from the workspace's monthly pool that the dashboard also uses: `generate_campaign` (both modes) counts against the workspace's campaign generation quota, and the credits for each AI image are set aside when the call is accepted; with too few credits nothing starts.
- Paid AI inference on the workspace's behalf: `manage_products` `import_from_url` (which also fetches the page from the open web) and `manage_campaigns` `generate_playbook`.
- Model calls with no credit charge: `manage_campaigns` `approve_market_copy` `operation: write_pending` writes waiting market copy at once (SparkleTree also does it in the background within about 2 minutes).
- Daily render limits, not credits: `render_video` modes video, campaign and still render on SparkleTree's video service within a daily per-workspace limit.
- Sandbox allowances: `render_video` `mode: squid` records a design in a sandbox (100 a day, 300 a week and 1,000 a month per workspace, not on Starter); `manage_brand` `render_check` loads a brand page version in a sandbox (20 per workspace per day).
- Quota: products, campaigns (`duplicate` included) and surfaces count against the plan's limits.

When credits, an allowance or quota run out, the action is blocked with `precondition_failed` and published campaigns keep serving. The plugin itself is free and MIT licensed.

## Data

Tool calls run as you, in one workspace, with your role. Removing the connector or disabling the plugin ends access.

- Privacy policy: https://app.sparkletree.io/legal/privacy
- Terms: https://app.sparkletree.io/legal/terms

## Documentation and support

- Documentation: https://docs.sparkletree.io/developers/agents/
- Setup and troubleshooting in this repo: [SETUP.md](SETUP.md)
- Support: support@sparkletree.io
- Rate limit: 120 requests per minute per connection.

## Develop

```
claude plugin validate --strict .
claude plugin validate --profile directory --strict plugins/claude/.claude-plugin/plugin.json
claude plugin validate --strict plugins/claude/skills
claude --plugin-dir plugins/claude
claude plugin eval . --allow-tools Skill
```

Layout, tool-name notes and writing rules are in [ORIENTATION.md](ORIENTATION.md). Changes are listed in [CHANGELOG.md](CHANGELOG.md).

## Versions

Five files carry a version. They describe two different things, so they do not all match, and that is by design.

| File | What it versions | Bump when |
| --- | --- | --- |
| `plugins/claude/.claude-plugin/plugin.json` | The Claude plugin package: skills and commands | Anything in this repo that a user of the plugin can notice |
| `plugins/codex/plugin.json` | The same package, portable manifest for Codex and the OpenAI portal | Always together with the Claude manifest, same number |
| `plugins/codex/.codex-plugin/plugin.json` | The same package, compatibility manifest for Codex | Always together with the Claude manifest, same number |
| `gemini-extension.json` | The same package, for Gemini CLI | Always together with the Claude manifest, same number |
| `server.json` | The hosted MCP server at `https://app.sparkletree.io/api/mcp`, as listed in the official MCP registry | Only when the server's tools, resources, auth or endpoint change |

The rules:

- The four plugin manifests are one version. They ship from the same commit and describe the same package, so they always carry the same number.
- `server.json` follows the server, not the plugin. The server lives in the SparkleTree monorepo, and its version there (`MCP_SERVER_VERSION`) and the one here must agree; the monorepo's `mcp-version-sync` job fails a merge request while they differ. A skill or docs change here never bumps it.
- When a server change lands, both move: bump `server.json` to match the server, bump the plugin manifests because the skills that describe the tools changed, and name the registry version in the changelog entry (as 0.1.3 does for registry 1.0.2).

Releasing:

1. Bump the version with the maintainer tooling in the SparkleTree monorepo (`docs/plugin-submissions/plugin-ci/README.md` there says how). It rewrites the four plugin manifests, or `server.json`, and opens a changelog stub. Fill in the stub.
2. If any file under `plugins/claude/skills/` changed, regenerate `plugins/codex/skills/` with the sync tool described in that same README.
3. Run the same checks CI runs, as that README describes.
4. Commit and push. On `main`, CI tags the commit `plugin-v<version>`, and the publish job tags `server-v<version>` once the registry lists that version.

What CI enforces on every push:

- Only Markdown, text, JSON, YAML and image files (plus `LICENSE` and `.gitignore`), no `agents/`, and skill frontmatter of `name` and `description` only. Anthropic's directory refuses anything else from an organization that is not Verified.
- `plugins/claude/` holds only `.claude-plugin/`, `.mcp.json`, `skills/`, `README.md` and `LICENSE`, its README has at least 40 words outside code blocks, and no file inside it contains `../`.
- The four plugin manifests agree, the two Codex manifests agree and meet OpenAI's field limits, `plugins/codex/skills/` matches `plugins/claude/skills/` with no Claude-specific wording remaining, and `CHANGELOG.md` has a section for the plugin version and mentions the current `server.json` version.
- A change under `plugins/`, `.claude-plugin/`, `.agents/`, `assets/` or to `gemini-extension.json` without a plugin bump fails. A manifest change that only moves its version is the bump itself and passes. Neither version may go backwards.
- On `main`, the registry publish reads `server.json` only. It skips when the registry already lists that version, and refuses when the version was published before or is lower than the registry's latest. A plugin-only release is therefore a no-op for the registry.

The CI definition and its scripts live in the SparkleTree monorepo; `.gitlab-ci.yml` here only includes it. How tagging and the registry publish are set up is described there (`docs/plugin-submissions/plugin-ci/README.md`).

Anthropic's plugin directory lists `main` with plugin path `plugins/claude`: the same server (`https://app.sparkletree.io/api/mcp`) as every other install.

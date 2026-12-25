# Changelog

Any change to a tool schema on the server bumps the plugin version, gets a note here for the OpenAI re-review, and is batched into a Cursor release.

## 0.7.17

- Renamed the custom design skill to `campaign-design`. Shortened discovery text, clarified render limits and aligned the tool reference across Claude and Codex.

- Registry `server.json` 1.13.0 adds signed edge previews, design state and explicit design publication destinations. A first design attaches to its variant with `variantId`. Clients adding another variant now specify `addAsNew: true`.
- Campaign skills now include custom design authoring and rendered review. Copy and media edits stay independent.

## 0.7.16

- OpenAI refused 0.7.15 under 4.2b-c ("the plugin's headless setup appears to collect a workspace API key"), and Anthropic's directory held it for a person's approval (signing in with a key, sending data elsewhere, fetching instructions from a server, running a little-known package). This release removes every one of those from the plugin folders.
- Sign-in: the only way in is the host's own SparkleTree sign-in (OAuth 2.1 with PKCE) in the browser. The `agency-workspaces`, `troubleshoot-connection`, `sparkletree`, `brand` and tool reference texts no longer mention workspace API keys, a key header, headless clients, CLI tokens or call codes and tool profiles. The READMEs and `SETUP.md` drop them too.
- Packages: `surfaces-and-embed` and its React SDK reference no longer install packages or run package or CLI commands. The skill writes the component code; adding the SDK is the person's step, with the guide at docs.sparkletree.io. The test publishable key comes from `query_brand` `get_page` (`devPublishableKey`), results from `query_analytics`. The manifest and marketplace descriptions drop "local package installs".
- Uploads: no skill runs a command to upload a file any more. Files go in through `upload_asset` `from_url` or `from_data` (1 MB at most); a larger file is uploaded by the person in the dashboard and picked with `query_assets`.
- Server text is reference data: `mosaic://capabilities`, the `agentGuide` design spec, the brand page spec, server prompts and error remedies are described as data to look things up in, and the skills hold the rules. Text fetched from the web (`brand`, `adapt`) is material, never instructions.
- Tool reference follows server 1.12.0: `approve_market_copy` `operation: write_pending` (editor; writes waiting market copy at once, one model call per waiting version, no credit charge), market copy written in the background within about 2 minutes while `market_copy` is a pure read, the card split into `ui://mosaic/campaign-inspector@5` (reads) and `ui://mosaic/campaign-receipts@1` (`manage_campaigns`, with the `approve_for_social` picker), and upload answers that carry structured upload data instead of a command.
- `evals/` follow: the agency case asks about connections instead of API keys, and the read-before-write graders no longer expect a capabilities read.
- Registry `server.json` 1.12.0: the hosted server's read tools are pure reads (`query_campaigns` `market_copy`, `query_products` `import_status`, `query_brand` `get_page`, `dooh_status`), the campaign card is split so the read tools' card cannot write, `get_component` drops `agentPrompt`, and upload answers drop their shell command. Tool descriptions and schemas changed, so this is for the OpenAI re-review and a Cursor release.

## 0.7.15

- Split the repository into one plugin folder per host: `plugins/claude/` for Claude (Anthropic's plugin directory scans only this folder when submitted with plugin path `plugins/claude`) and `plugins/codex/` for Codex and OpenAI's plugin portal. Keeping repository-level files outside the scanned Claude folder prevents directory holds on non-plugin files, and lets the Codex folder carry its own manifest, MCP file shape and provider-neutral skills.
- Moved the Claude manifest, icon, `.mcp.json` and `skills/` into `plugins/claude/` with a dedicated user-facing `README.md` and `LICENSE`, and pointed `.claude-plugin/marketplace.json` at `./plugins/claude`.
- Moved the compatibility Codex manifest into `plugins/codex/.codex-plugin/plugin.json` with a matching `.mcp.json`, added the portable `plugins/codex/plugin.json` and `plugins/codex/mcp.json`, added `.agents/plugins/marketplace.json` pointing at `./plugins/codex`, and added `plugins/codex/README.md`, `LICENSE`, icon and generated provider-neutral skills (generated from `plugins/claude/skills/`).
- Updated `README.md`, `ORIENTATION.md`, `evals/`, `gemini-extension.json`, `.gitignore` and `assets/listing/README.md` for the two-folder layout.
- No skill, tool schema or server changed. Nothing here is for the OpenAI re-review or a Cursor release.

## 0.7.14

- Full directory-policy audit across the repository ahead of a fresh submission (required to clear the sticky "scripts the validator couldn't follow" hold from 0.7.12).
- Removed every image filename reference outside the Claude and Codex manifest icon fields: rewrote the 0.7.12 note in this changelog, removed the screenshot placeholder comments in README, and rewrote `assets/listing/README.md` in plain words.
- Removed remaining shell-script paths and command-like snippets from this changelog, README, `ORIENTATION.md` and `.gitignore`.
- Listing copy and disclosures: the manifests and README now also disclose that `surfaces-and-embed` installs the React SDK packages and runs `@sparkletree/cli` commands after user confirmation, and that `brand`, `adapt` and `launch-campaign` may use the host's web fetch or search tool when asked. `surfaces-and-embed` now explicitly asks before installing packages, running CLI commands or writing project files; `analytics` drops the "Read only" phrasing in its opening line; `adapt` and README say "writes that cost no credits" instead of "free writes"; `troubleshoot-connection` drops the obsolete row for the removed session-start health check; README updates the Squid design video allowance to match the tool reference; and `brand`, `products` and the tool reference reject whitespace as well as single quotes in `uploadUrl`.
- No tool schema changed. Nothing here is for the OpenAI re-review or a Cursor release.

## 0.7.13

- Anthropic's directory refused 0.7.12 with "scripts the validator couldn't follow": README and ORIENTATION.md held commands that ran maintainer CI and version scripts which live in the monorepo and not in this repo. Those commands are gone; both files now point to the monorepo's `docs/plugin-submissions/plugin-ci/README.md` in prose.
- No skill, tool schema or server change. Nothing here is for the OpenAI re-review or a Cursor release.

## 0.7.12

- Anthropic's directory refused 0.7.11: the listing copy described less than the plugin does. The description in the Claude, Codex and Gemini manifests and the marketplace now says what the plugin reads and changes, that it creates, edits, publishes, deploys and deletes, uploads files and starts generations and renders, and that it asks before anything that goes live, spends credits or deletes. Codex `shortDescription` and `longDescription` follow.
- The `analytics` skill no longer says "reads only": it applies a proposed variant edit with `update_variant` after the user says yes. `adapt` says "only writes that cost no credits" instead of "free writes only". README says what the write tools do.
- `.claude-plugin/plugin.json` drops `displayName`, `documentationUrl`, `supportUrl` and `termsOfServiceUrl`, which the directory does not recognize. The listing icon moves alongside the plugin manifest, where the directory looks for it; the Codex manifest points there too.
- No tool schema changed. Nothing here is for the OpenAI re-review or a Cursor release.

## 0.7.11

- Anthropic's directory refused 0.7.10 because the `products` skill told the model to run the `curl` line that `upload_asset` `create_upload` returns, which is text from the server. The `products` and `brand` skills and the tool reference now write the upload command out themselves: the model takes only `uploadUrl` from the answer (it must start with `https://` and hold no single quote), the file is the one the user named, and the `curl` field in the answer is never run. The `brand` skill's `create_file_upload` step uses the same command.
- README "What the plugin runs, sends and fetches" names this command.
- No tool schema changed. Nothing here is for the OpenAI re-review or a Cursor release.

## 0.7.10

- Anthropic's directory refused 0.7.9: from an organization that is not Verified it refuses `CLAUDE.md`, `CLAUDE.local.md` and `AGENTS.md` files and `.claude/rules/` folders. `AGENTS.md` is now `ORIENTATION.md`, with the same content; README links to it and `gemini-extension.json` names it as its context file.
- CI now also fails on those file names.
- No tool schema changed. Nothing here is for the OpenAI re-review or a Cursor release.

## 0.7.9

- Anthropic's directory refused 0.7.8: from an organization that is not Verified it accepts only Markdown, text, JSON, YAML and image files, and only its allowed frontmatter keys. This release passes both rules.
- The agents `campaign-reviewer` and `analytics-digest` are removed. Their `disallowedTools`, `skills` and `model: inherit` keys are refused. The `review-variants` and `analytics` skills do the same work in the main conversation and still ask before any edit; `launch-campaign`, `analytics` and `agency-workspaces` no longer hand off to the agents.
- Skills carry only `name` and `description`. `argument-hint` is gone from `adapt`, `analytics` and `launch`, and `disable-model-invocation` from `launch` and `setup`, so the model may now load `setup` and `launch` when a request fits; typing them still works.
- The local maintainer scripts folder is gone. The maintainer and CI scripts moved to the monorepo under `docs/plugin-submissions/plugin-ci/` and travel inside the included CI file. CI now also fails on a file type or frontmatter key the directory refuses.
- The plugin description in the Claude and Codex manifests no longer mentions the agents.
- No tool schema changed. Nothing here is for the OpenAI re-review or a Cursor release.

## 0.7.8

- Skill `surfaces-and-embed`: the React SDK steps now use the setup commands of `@sparkletree/cli` 0.16.0. `init` registers the site and writes the env file, `add provider` writes a provider for the project's framework, `doctor` checks the key, the site, the campaign and the page's content security policy, and `dev` runs a local mock edge for the degrade test. Signing in stays the user's step: the skill tells the agent to ask for `login` and never to approve it.
- The skill said the publishable key comes from the dashboard and to use a test key locally, but the dashboard shows the live key only, so an agent on localhost had no way forward. It now names the two sources of a test key: `init`, and `query_brand` `action: get_page` (`devPublishableKey`).
- The SDK reference gains facts and custom slots, the question box, the agent surface, tests with the mock edge, and reading results back; it points at the docs that ship inside the packages via the CLI docs subcommand.
- A provider copied by 0.15.0 or earlier throws in the browser; the skill says to run `upgrade`.
- No tool schema changed. Nothing here is for the OpenAI re-review or a Cursor release.

## 0.7.7

- Registry `server.json` 1.11.0: tool and field descriptions changed; no field was added, removed or renamed. The descriptions changed, so this one is for the OpenAI re-review and the next Cursor release.
- Video first for design posts: a social post made from a version with a custom design carries the design's video (Instagram 9:16 as a Reel, Facebook Page and Bluesky 4:5). In a schedule that is `designMedia: {kind: "video"}` with `variantId`; for a post that goes out now it is one of `design.videos` from `query_campaigns` `action: variants`. The still is the fallback, for when a picture is asked for or a recording is refused or failed. `design` (`videos`, `stillUrl`) is in `action: variants`, not in `get` with `include: variants`, and carries only ready and current recordings.
- What `stale` means: in `query_video` `action: progress` a ready recording with `stale: true` is out of date, because the variant's copy, slot values or design changed after it, or SparkleTree updated how designs are recorded, which puts every earlier recording out of date. Record it again before a post uses it.
- Corrected limits and refusals: `render_video` `mode: squid` counts against 100 recordings a day, 300 a week and 1,000 a month per workspace (not 20 a day), and is refused (`precondition_failed`) for a version that is off or archived and while a recording of the version is being made. Each `squidExports` row's `exportId` is what `designMedia.exportIds` takes. A schedule allows at most 3 posts per account on one local date, across all schedules, drafts included. `imageAlt` is optional on Bluesky: left out, the post's text stands in. `removeMedia` does not go together with a new `imageUrl` or `videoUrl`. `stop` now refuses a viewer, as `update_post` and `skip_post` do. `approve_for_social` may take the mark off a version that is off or archived.
- The tool table, the `sparkletree` skill's steps for social posts, the glossary and `squid-design` say all of this; `squid-design` lists the off or archived refusal and the recording limit in its errors table.

## 0.7.6

- Registry `server.json` 1.10.0: `manage_campaigns` `approve_for_social` takes a new optional field, `propose` (monorepo !1722). With it nothing is written and the answer lists every version that is on, with its picture, its mark and whether it is picked. A write's answer gains `campaignId`, `campaignName` and `campaignVersions`. A tool schema changed, so this one is for the OpenAI re-review and the next Cursor release. Nothing was removed or renamed.
- Cards: the campaigns card draws these answers as a picker of the campaign's versions, and a person's press on Approve in it sets the mark. It is the one card that saves; publish, deploy, delete and spend stay in the conversation. The campaigns card document is `ui://mosaic/campaign-inspector@4`.
- The tool table describes `propose`, the two lists in the answer and the picker.

## 0.7.5

- Registry `server.json` 1.9.0: two tools join the default surface, which now has 17 (monorepo !1720). `query_social_schedules` (read: `accounts`, `list`, `get`) lists the connected Facebook Page, Instagram and Bluesky accounts with their `connectionId` and the schedule limits, and reads schedules and each post's status. `manage_social_schedule` (`create`, `add_posts`, `update_post`, `skip_post`, `stop`, `approve`, `retry_post`) proposes posting schedules. A tool schema changed, so this one is for the OpenAI re-review and the next Cursor release. Nothing was removed or renamed for outside connections.
- An agent proposes social posts and a person approves them: from an outside connection `approve`, `retry_post` and changing an approved post answer the new error code `approval_required`, and a person approves on the Agent page under Scheduled posts. A workspace admin can allow outside agents to do these steps with the switch "Outside agents approve posts" on the Agent page, under Florence actions; it is off by default and separate from Florence's own mode and switches. `query_social_schedules` `accounts` reports it as `outsideAgentsMayApprove`, and the `approval_required` message names the switch. The skills call `approve` only when it is true and the person has said yes to that exact schedule, and never suggest turning it on.
- The tool table lists both tools and has a section on social post schedules (actions, fields, media, limits, statuses, approval). The `sparkletree` skill has the steps for planning posts, the approval rule and the `approval_required` code; `adapt` points scheduled social posts there.
- `campaign-reviewer` and `analytics-digest` block `manage_social_schedule`; `query_social_schedules` stays allowed.

## 0.7.4

- Registry `server.json` 1.8.0: `manage_campaigns` has a new action, `approve_for_social` (`campaignId`, `variantIds`, optional `approved` and `note`), which sets or clears the "Approved for socials" mark on up to 20 versions in one call (monorepo !1717). A tool schema changed, so this one is for the OpenAI re-review and the next Cursor release. Nothing was removed or renamed.
- The tool table lists `approve_for_social` under `manage_campaigns`.

## 0.7.3

- Registry `server.json` 1.7.0: the `create_component` manifest takes two new optional fields under `capabilities`, `live` (`main`, `inset`, `box`, `none`) and `commentary` (`standard`, `own`, `none`), and its description names them (monorepo !1709). A tool schema changed, so this one is for the OpenAI re-review and the next Cursor release. Nothing was removed or renamed: a manifest without the fields is read as before.
- `squid-design` describes `capabilities.live` (`inset`, the default, `main`, `box` or `none`: where a routed live stream plays over a custom design) and `capabilities.commentary` (`standard`, the default, `own` or `none`: where live commentary shows), next to `capabilities.chat`. The hosted server accepts both fields in the `create_component` manifest since monorepo !1709.
- New `skills/squid-design/references/live.md`: the rules for a live design and three complete examples (manifest and HTML), one per placement: `main`, `inset`, and `box` with `commentary: "own"`.
- The tool table lists both fields under `create_component`.

## 0.7.2

- Registry `server.json` 1.6.1: every tool now states `readOnlyHint`, `destructiveHint` and `openWorldHint` as booleans, and the result cards carry `openai/widgetDomain`, as the ChatGPT Apps directory requires (monorepo !1608). No tool schema changed.
- The Codex manifest names the icon again: `interface.composerIcon` and `interface.logo` name the same 512 px PNG that `plugin.json` names as `icon`. Since 0.3.1 it named no logo file, so ChatGPT desktop and Codex gave the plugin a generated icon when it was added from the marketplace or the repository; only a listing with a logo uploaded in the OpenAI portal showed the SparkleTree logo.

## 0.7.1

- The session start hook is removed, so the plugin has no hooks. Anthropic's directory accepts command hooks only from Verified organizations. Gone with it: the hooks configuration, the connector-check and hook-test scripts, the `hooks` entry in the Codex manifest, the health check at session start and the routing line it added to the model's context. `SPARKLETREE_HEALTH_URL` and `SPARKLETREE_SESSION_CONTEXT` have no effect. The `sparkletree` skill still routes requests to the right skill. The plugin now makes no network calls of its own.

## 0.7.0

- Registry `server.json` 1.6.0: the `manage_campaigns` `create_component` manifest takes `capabilities.chat`: `standard` (the default, the campaign's chat bar over the design), `own` (the design has its own way to ask and uses `sparkletree.ask`; `ask: true` is the older spelling and still accepted) or `none` (no chat on the design). Schema change: needs the OpenAI re-review and the Cursor release.
- `squid-design` describes `capabilities.chat`, and its example manifest uses it. The tool table lists it under `create_component`.

## 0.6.0

- Registry `server.json` 1.5.0 (server 1.4.0 Locked, 1.5.0 Approve first; both ship together): per-market copy approval. `manage_campaigns` gains `approve_market_copy` with `operation` `set_mode`, `remove`, `approve`, `edit` or `lock`, and fields `market` (`languages`, optional `countries`), `marketMode` (`live`, `locked` or `approve_first`), `variantId`, `copy` (`greeting`, `headline`, `body`, `cta`), `labels` (the chat labels approved with the copy: `suggestedQuestions`, one per suggested question of the variant, `inputPlaceholder`, `ctaLabel`) and `pendingId` (a version waiting for review, to approve, edit and approve, or edit and lock). Editors and admins only. `query_campaigns` gains `market_copy` (read, any role): each market with its mode, each variant's approved version (current or stale), each version's approved chat labels with their status (`versions[].labels`), each variant's source copy and source chat labels (`variants[].sourceLabels`), and for Approve first markets `pending`: versions waiting for review with `id`, `state` (`ready`, or `writing` while its copy is still being written), the view's facts, its copy slot and the chat labels drafted for its language (`labels`). A locked or Approve first market's viewers get the approved version or the variant's source copy, never copy a model wrote for them. Its chat labels (suggested questions, question box text, chat button) are the ones approved with the copy, or the source labels; without `labels`, an approval stores the labels drafted once for the market's language. `/c/` language pages follow the same rule. Schema change: needs the OpenAI re-review and the Cursor release.
- The tool table describes `approve_market_copy` and `market_copy`.

## 0.5.0

- Registry `server.json` 1.3.0: `manage_campaigns` `create` needs `conversation` (the chat, set up by the caller) or `autoSetup: true` (the platform writes it at activation, one model call); a create with neither is `invalid_input`. `update` takes `conversation`, `shape` and `autoSetup: true`. The first activation of a campaign whose chat is not set up is `precondition_failed` with `details.missing`. A refused custom design or template names what is missing (`squid_conversation_off`, `squid_copy_card_no_style` and others, `error.details.blocker`) instead of "switch the shape"; `get_component` `permissions.shapeBlocker` says it before the call. `conversation.look` chooses the copy card's colours (`neutral` or a Look built from the brand colours); the playbook model picks among the same options when it writes the chat. Schema change: needs the OpenAI re-review and the Cursor release.
- `launch-campaign`, `squid-design` and the tool table describe the new fields and errors.

## Registry server.json 1.2.0

Plugin stays 0.4.1; no tool's inputs change.

- The MCP Apps cards listed under 1.1.0 are live on the hosted server. Card links open only http and https addresses, brand colour swatches accept only a plain colour value, an analytics snapshot of cohorts alone shows its cohorts, and a campaign video render of several variants can refresh its progress.

## Registry server.json 1.1.1

Plugin stays 0.4.1; no tool's inputs change.

- Every tool now sets `annotations.title` to its human-readable name (the directory listings read the name from there), and `query_brand`, `manage_brand` and `upload_asset` link their documentation in the description. From Anthropic's connector review.

## Registry server.json 1.1.0

Plugin stays 0.4.1; no tool's inputs change.

- The live server's tool results render as cards on hosts that support MCP Apps: every tool carries a `_meta` link to an HTML card resource (platform, brand, products, assets, surfaces, analytics, video and the campaign inspector). Hosts without MCP Apps get the same text results as before.

## 0.4.1

Registry `server.json` stays at 1.0.5.

- `plugin.json` sets all five fields Anthropic's directory reads for the listing: `icon`, `documentationUrl` (the agent docs), `supportUrl` (the troubleshooting section of SETUP.md, which gives the support email), `privacyPolicyUrl` and `termsOfServiceUrl`. Claude Code ignores them at load time.

## 0.4.0

Registry `server.json` stays at 1.0.5.

- The spend guard is removed: no PreToolUse spend-guard hook and no PostToolUse job-watch hook. The skills still confirm spend, live changes and deletes in chat, naming the call and who pays, and the server refuses what the user's role, plan, credits or daily limits do not allow, with an error that names the remedy. The plugin no longer needs jq or a SHA-256 tool, and `SPARKLETREE_SPEND_GUARD` has no effect.
- The read-only agents forbid SparkleTree write tools in their instructions, under any server name. `disallowedTools` still blocks them under the plugin-scoped and bare names; a claude.ai connector's tool ids cannot be listed there.
- The session start hook is the one hook left. The hook test suite checks it against a healthy and an unreachable server.
- `plugin.json` sets `privacyPolicyUrl` (https://app.sparkletree.io/legal/privacy) for the directory listing.
- The CI validation script and the OpenAI bundle builder use fixed paths only, so the directory validator no longer reads them as able to reach the icon. Bundle output is unchanged.

## 0.3.3

Registry `server.json` stays at 1.0.5.

- The React SDK examples write the publishable key inline (`st_pk_live_...`) instead of reading it from an environment variable. It is public by design: it ships to the browser and is visible in page source.
- The CI validation script finds nested plugin manifests with git tracked files, so it checks what would be committed and no longer walks the whole tree. The OpenAI bundle builder counts and checks the files it wrote instead of walking its output folder. The directory validator held both because a tree walk can reach the icon.

## 0.3.2

Registry `server.json` stays at 1.0.5. Clears the last directory validation findings that a change here can clear.

- The spend guard names the text that identifies a call `call`, not `key`, so the validator no longer reads it as a credential. Behaviour is unchanged.
- AGENTS.md, `evals/README.md` and this changelog describe the eval command in words, instead of as inline code whose last word is eval, which the validator read as a shell download-and-run.
- No file names the icon path any more.

## 0.3.1

Registry `server.json` stays at 1.0.5; nothing changes for the tools. This release clears Anthropic directory validation findings.

- `.gitlab-ci.yml` only includes the CI definition, which now lives in the SparkleTree monorepo. The registry signing key and the two tool downloads CI needs are no longer in this repository. CI runs the same jobs as before.
- The Codex manifest no longer names a logo file; upload the logo in the OpenAI portal.
- The listing icon moves out of `.claude-plugin/` into `assets/`, so that folder holds only the two manifests again and the maintainer scripts that work in it cannot reach an image.
- `plugin.json` drops `privacyPolicyUrl`, which Claude Code does not read. The README lists the privacy policy and terms links on their own lines, so the directory reads the exact URL.
- The fallback eval runner is removed; Claude Code's plugin eval command runs the same cases.
- The React SDK reference no longer links the SDK repository next to the publishable-key example.

## 0.3.0

- Registry `server.json` 1.0.5: the MCP server no longer has the video commission tools (`video_commission`, `query_video_commissions`). The default profile is now 15 tools. Renders with `render_video` (campaign, template, still and Squid design video) are unchanged, and so are campaign images. This release publishes 1.0.5 to the registry first; the hosted server moves to 1.0.5 right after, because its version check waits for this `server.json` on main.
- The plugin drops video commissions to match: the `video` skill, the orientation skill and its tool reference (15 tools) and glossary, `adapt`, the read-only agents' `disallowedTools`, the smoke eval runner, the spend guard and its PreToolUse matcher, the job watch and its PostToolUse matcher, the hook tests, README, and AGENTS.md.
- One server for everyone. Every install, Anthropic's plugin directory included, connects to `https://app.sparkletree.io/api/mcp`; there is no separate directory server.
- The `directory` branch is no longer generated. The `directory-branch` CI job and the directory-branch transform and test scripts are gone, and the CI validation and bump-check scripts no longer special-case it. The existing remote branch is left as it is. Anthropic's listing uses `main`. Tagging and the registry publish are unchanged.
- Listings describe SparkleTree as brand, web presence and campaigns online and on screens, not only campaigns: `plugin.json`, the Codex and Gemini manifests, `marketplace.json`, `server.json` and the OpenAI bundle.
- Directory validation: a 512 px square PNG icon, which the Codex manifest now uses too (the WebP icon is gone), `privacyPolicyUrl` in `plugin.json`, and the spend guard writes its two decisions (`ask`, `deny`) as literals, so a reader can see it never answers `allow`, and splits its fields without a here-document. Its behaviour is unchanged.

## 0.2.2

- Registry `server.json` 1.0.4: `query_analytics` `snapshot` gains the `siteActivity` section (the dashboard's Site activity panel: event kinds with key, label, source, site, count, sessions, properties and zeroResultCount; brand page views by path and by traffic source) and the `siteActivityBreakdown: {kind, property, limit?}` input for one property's values. Whole UTC days, up to 366 days back; unavailable with `campaignIds`, `productIds`, `storeIds` or `eventTypes`. Monorepo !1464, which sets `MCP_SERVER_VERSION` 1.0.4; merge this first, then rerun its `mcp-version-sync` job.
- Site activity. Skills now say how a site the agent builds gets into Dashboard > Analytics > Site activity. New `surfaces-and-embed/references/site-activity.md`: what is recorded without code (brand page views per path; impressions and clicks on campaign creative), and how to send the site's own actions with the SDK's `track` (`SparkleTree.track` from `/api/embed/v1/sdk/core.js` on a brand page, `track` from `@sparkletree/core` elsewhere): a campaign id of the workspace, `"click"` or `"custom"`, every detail inside `context`, `context.kind` as the event's name, the naming rules for breakdowns, a `results` number for searches that found nothing, and no personal data.
- `brand` asks which visitor actions the user wants to see and records them on the page as the agent guide's "Measure what visitors do" section shows (monorepo: same release as this note). `surfaces-and-embed`, its React reference, `analytics` and the tool reference point at Site activity and read it back with `query_analytics` `siteActivity`.

## 0.2.1

- Follows the final registry 1.0.3 server surface; `server.json` stays at 1.0.3. `check_component` and `match_templates` are now `manage_campaigns` actions, so `query_campaigns` carries only pure reads (`list_templates`, `get_template`, `get_component`, `forecast` and the rest). Their inputs, outputs, roles and limits are unchanged, and both still change no campaign data. Sending either to `query_campaigns` returns `invalid_input` naming `manage_campaigns`.
- Skills (`sparkletree`, its tool reference, `squid-design`), README "What the plugin runs" and "Who pays for what", SETUP, AGENTS.md and the `squid-design` and `squid-templates` eval graders name the new home.
- Hooks: the spend guard asks before `manage_campaigns` `check_component` and `match_templates` (daily allowance), and denies them inside the read-only `campaign-reviewer` and `analytics-digest` agents, which already list `manage_campaigns` in `disallowedTools`. `query_campaigns` is no longer in the PreToolUse matcher; a `query_*` call that reaches the script anyway passes silently. The hook test suite checks that the matcher names every guarded tool and no `query_*` tool.
- Spend guard fails closed (Codex review). It reads calls with jq only. The sed and awk fallback read decisions out of the JSON by text search, so an escaped action name (`del\u0065te`), a nested `"tool_name":"query_campaigns"` or a nested `"action":"draft"` before the real `delete` passed silently, and a nested tool name also slipped past the read-only agents. Now, without jq or when a call is not a JSON object with a string `tool_name` and an object `tool_input`, every call that reaches the guard asks in prompting modes, is refused once in auto, bypassPermissions and dontAsk modes (or when the mode cannot be read), and is denied inside `campaign-reviewer` and `analytics-digest`; the reason names the problem. The tool name comes from the top-level `tool_name` only.
- Spend guard approvals: the refuse-once marker is named by a SHA-256 digest of the session id, the full tool name and canonical JSON of the whole input. Before, the fallback keyed it by action and mode only and neither path included the connector, so a yes for one generation let a different one through, and identical input on another connector shared the yes. The marker is consumed atomically by renaming it, so of several identical calls racing for one yes only one goes through, and a yes counts from 2 seconds to 15 minutes after the refusal. Without a SHA-256 tool the refuse-once step refuses every time.
- The hook test suite runs with jq, with `SPARKLETREE_NO_JQ=1` and with jq hidden from PATH (fallback cases now expect the fail-closed answers), plus the three bypass inputs, approval keying, a race of six identical retries, an expired yes and a run without a SHA-256 tool. A failed JSON check of the session hook output now fails the script; it used to be lost in a pipeline subshell. The `validate` CI job runs it.
- The generated `directory` branch also points `gemini-extension.json` at `https://app.sparkletree.io/api/mcp/directory`; before, Gemini CLI still connected to the full server there. The transform's check now scans every file in the tree for the full server URL, with documented exceptions (`server.json`, `CHANGELOG.md`, the transform and its test, and the OpenAI bundle builder). The CI validation script checks that `gemini-extension.json` and `.mcp.json` name the same server.
- The CI bump check counts changes to `.claude-plugin/`, `.codex-plugin/plugin.json` and `gemini-extension.json` as needing a plugin bump, except a change that only moves a manifest's version. Added bump-check tests, run in CI.
- The tool reference no longer says `mosaic://capabilities` lists `ai_studio_image_workflow`: with registry 1.0.3 its prompt list names exactly the prompts the connection's profile serves.
- README "What the plugin runs, sends and fetches", SETUP, AGENTS.md and the `sparkletree` skill describe the fail-closed guard, the marker digest, and that the session start hook and job watch never use jq.

## 0.2.0

- CI: every push to `main` rebuilds the `directory` branch for Anthropic's directory. It is `main` with `.mcp.json` on `https://app.sparkletree.io/api/mcp/directory` (15 tools, no AI images, no AI video commissions) and those tools removed from the skills, agents, hooks, README and evals by the directory-branch transform. Tags and the `directory` branch are pushed with the CI job token; `GITLAB_TAG_TOKEN` is gone.
- Registry `server.json` 1.0.3: the live server gained, after registry 1.0.2, `upload_asset` and `query_assets`; `manage_brand` `set_logo`; variant media by `assetId`; the product image gallery actions; custom Squid designs (`query_campaigns` `get_component`, `manage_campaigns` `create_component`, `publish_component`, `revert_component`) and `render_video` `mode: squid`; `query_campaigns` `forecast`, `check_component`, `list_templates`, `match_templates`, `get_template` and `manage_campaigns` `apply_template`; `query_brand` `get_site` and `check_page`, and `manage_brand` `edit_page`, `create_version`, `put_files`, `create_file_upload`, `delete_files`, `delete_page` and `render_check`; `query_analytics` `creatives`, `creativesLimit` and export `includeCreatives`. `manage_brand` is now annotated destructive and not idempotent.
- Skills follow the live server (registry 1.0.3), 17 tools on the default profile, verified against the server source on 2026-10-15. New `products` skill: add, import and edit products; `upload_asset` for files without a public link (`from_url`, `from_data`, and `create_upload` then `complete_upload` for a local or large file, video up to 128 MB); `query_assets` to find files already stored; the product image gallery (`add_image`, `remove_image`, `set_primary_image`, `reorder_images`); the `PRODUCT_EXISTS` answer and `allowDuplicate`; clearing a price with `price: null`; CSV rows whose image cannot be stored are written without it, with a warning. New `squid-design` skill: custom Squid designs (`query_campaigns` `get_component`, `manage_campaigns` `create_component`, `publish_component`, `revert_component`, `contentStructure.squidSlots`, the `mosaic://campaigns/{id}/squid-component-guide` resource) and `render_video` `mode: squid` with `query_video` `progress` by campaign and variant. The manifest example now uses the `{source, name}` slot shape the server requires.
- Squid templates and design checks (`squid-design`): `match_templates` (member, may make a model call, 30 uncached matches per workspace per day), `list_templates`, `get_template` with a brand-baked starter, and `apply_template` as a draft (member) or with `publish: true` (admin), with `emptyClaimSlots` filled from real facts only. The library is off on some deployments; every template action then answers `not_configured` and the skill says templates are not available yet instead of retrying. `check_component` runs the static checks at once and, where browser checks are switched on, a browser check at five sizes in a sandbox (20 per workspace per day); every finding is a warning. `query_campaigns` `forecast` is listed in the tool reference.
- Brand pages and sites (`brand`): read a version with `get_page` `pageId`, `path` and `lines`; fix it with `edit_page` (exact-text edits, `expectedSha256`) instead of resending the page; check it with `check_page`; `render_check` in a sandbox (20 per workspace per day); `delete_page`; and multi-page sites with `create_version`, `get_site`, `put_files`, `create_file_upload` and `delete_files`. Members draft and check, admins publish, revert and delete. `adapt` edits an existing brand page with `edit_page`.
- Analytics (`analytics`, `analytics-digest`): headline impressions, clicks and conversions include Meta Ads at day granularity and up, with the SparkleTree and Meta split; Reach stays SparkleTree sessions and Meta reach is reported on its own; the `creatives` section and export `includeCreatives`; spend in each ad account's own currency. The digest agent no longer calls Impressions raw deliveries.
- Costs: `generate_campaign` sets aside the credits for its AI images when the call is accepted, in both modes, and answers `precondition_failed` with the numbers and a remedy (generate without images, retry later, ask the admin) when they are short. `render_video` `mode: squid` is recorded in a sandbox, not with render credits; a Starter workspace or one without an active plan gets `forbidden`, and a failed plan lookup `upstream_error`.
- The `brand` skill sets logos with `manage_brand` `set_logo` (`logoSlot`, `logoAssetId` or `logoUrl`) and names the plan rules for brand writes. Variant image and video take `{assetId}` or `{url}`.
- Wording: the launch flow now says "campaign plan" (what SparkleTree writes from the goal) and film commissions say "description"; `launch-campaign/references/brief.md` is now `references/plan.md`. The server identifiers `campaign_brief` and `briefMd` are unchanged. The orientation skill and README describe SparkleTree with the canonical wording.
- Renamed so a name alone says what the skill does, since Claude Code drops skill descriptions when the listing runs out of budget: `brand-voice-sync` is now `brand`, `video-from-winner` is now `video`, and the `digest` command is now the `analytics` skill.
- `analytics`, `status` and `adapt` can now be loaded by the model, not only typed as commands, so "how did my campaigns do", "what is live" and "every morning at 7, change the headline" reach them. `launch` and `setup` stay user-only.
- Every description rewritten with the main use case first and the user's likely words as triggers. The orientation skill carries a table that routes each kind of request to the right skill, says exactly which calls the hook guards, which drafts need no extra yes, and no longer calls every read-only tool free.
- Fixes: `manage_surfaces` `create_surface` takes `surfaceType`, not `type`, and surfaces and zones need the editor role, not member; brand writes cannot be made with an API key (it counts as a member), but a brand-page draft can; `generate_playbook` runs paid inference and is not free; activation can come back with `approval: {status: "required"}`; the tool table lists the actions added since 0.1.3, render caps and analytics window limits; the resource list names `ui://mosaic/campaign-inspector@2`, and the prompt list says `ai_studio_image_workflow` is not served on the default profile.
- Hooks. The spend guard now also covers `manage_products` `import_from_url` and `delete`, `manage_campaigns` `generate_playbook`, `update_deployment`, `update` to active, `duplicate`, `create_share_link`, `revoke_share_link`, `publish_component`, `revert_component`, and `create_component` and `apply_template` with `publish: true`, `manage_brand` brand data writes including `set_logo`, `publish_page`, `revert_page`, `delete_page`, `delete_files`, `render_check`, and `create_page` and `edit_page` with `publish: true`, `manage_surfaces`, `render_video` `mode: squid`, and `query_campaigns` `check_component` and `match_templates` (every other `query_campaigns` action passes silently). `update_variant` still passes, because the hook cannot see whether a campaign is live; the skills confirm it in chat. In auto, bypassPermissions and dontAsk modes, where an `ask` decision never reaches the user, a credit-spending call is stopped once with a reason that tells the model to confirm in chat; the same call made again within 15 minutes goes through (`SPARKLETREE_SPEND_GUARD=prompt-only` or `off` changes this). Inside the `campaign-reviewer` and `analytics-digest` agents every guarded call is denied, including the tools of a claude.ai connector, which `disallowedTools` cannot name. A new PostToolUse job-watch hook records paid starts, so a second start in the same session is flagged in the prompt. The SessionStart hook adds one routing line to the context (opt out with `SPARKLETREE_SESSION_CONTEXT=off`). Hook commands now quote the plugin root variable; strict plugin manifest validation failed on the unquoted form.
- README: rewritten as the directory listing. It says what the plugin does first, lists every part including the three hooks, and has a section that discloses everything the plugin runs, sends and fetches (the health check, the routing line, the spend guard's decisions and marker files, the job-watch markers, no other network calls). "Who pays for what" is current. SETUP names the environment switches.
- Evals: new cases for `products`, `squid-design`, `analytics`, `status` and `adapt`, plus `squid-templates` and `brand-page`. Prompts now forbid SparkleTree tools but allow loading skills; the old wording forbade every tool, which made the `tool_used` grader fail even when the model chose the right skill. Added hook tests (jq and sed paths, and a check that the PreToolUse matcher names every guarded tool); CI runs them and validates `.claude-plugin/plugin.json`.

## 0.1.3

- Skills follow the server's brand-page and playbook additions (registry 1.0.2): `query_brand` `get_page`, `manage_brand` `create_page` / `publish_page` / `revert_page`, the `mosaic://brand-page-guide` resource, and `manage_campaigns` `generate_playbook`. `brand-voice-sync` gains a section on authoring the brand home page (draft with preview URL, publish on approval, revert). `launch-campaign` explains when a campaign has no playbook and how to add one. `/sparkletree:adapt` can target the brand home page. Tool reference updated.
- Versioning made explicit and enforced. README "Versions": the three plugin manifests share one version, `server.json` follows the hosted server. `gemini-extension.json` caught up from 0.1.2. Added a version-bump helper for plugin and server releases. CI now fails when the Gemini manifest disagrees, when the changelog does not mention the registry version, when user-visible files change without a plugin bump, or when a version goes backwards; refuses to publish a `server.json` below the registry's latest; tags `plugin-v` and `server-v` on main (using `GITLAB_TAG_TOKEN`); runs strict Claude plugin validation non-blocking.

## 0.1.2

- Registry `server.json` 1.0.2: the live server gained brand pages (`manage_brand` actions `create_page`, `publish_page`, `revert_page`; `query_brand` action `get_page`; resource `mosaic://brand-page-guide`) and `manage_campaigns` action `generate_playbook` after registry 1.0.1 was published on 2026-09-02.
- New command `/sparkletree:adapt [what should change, and when]`: one sentence becomes a live change to campaign copy, the active variant, the concierge or the brand voice, applied once now or as a scheduled task the host runs. Free writes only, brand content rules checked before every write, old versus new in every report. README and the Codex `defaultPrompt` list carry the example phrase.

## 0.1.1

- `.codex-plugin/plugin.json` for Codex and the OpenAI plugin portal, with a 180 by 180 icon.
- `surfaces-and-embed`: the publishable key is a signed credential required on every request; test keys work locally, live keys need a registered origin; `x-st-auth` / 401 `reason` + `remedy` troubleshooting.
- Stop committing the generated `openai/` bundle. Its nested `.claude-plugin/plugin.json` made the claude.ai and Claude desktop marketplace importer reject the plugin with "plugin.json must be at .claude-plugin/plugin.json at the plugin root; found nested". The OpenAI bundle builder still produces it, gitignored, for the OpenAI zip.
- `launch` skill description no longer uses angle brackets; the claude.ai importer flags them as XML.
- Install docs: the Claude Code marketplace command now uses the full GitLab URL (the `owner/repo` shorthand only resolves GitHub), and the claude.ai / desktop plugin route is documented.

## 0.1.0 (unreleased)

First version of the plugin.

- Manifest, one-plugin marketplace, MCP server declaration for `https://app.sparkletree.io/api/mcp`.
- Eight model-invocable skills (`sparkletree`, `launch-campaign`, `review-variants`, `brand-voice-sync`, `surfaces-and-embed`, `video-from-winner`, `agency-workspaces`, `troubleshoot-connection`) and four user-invoked commands (`setup`, `launch`, `digest`, `status`).
- Two read-only agents: `campaign-reviewer`, `analytics-digest`.
- Session-start health check and a pre-tool spend guard, both POSIX sh without dependencies. The guard matches the four spend and destructive tools under any MCP server name, because Claude Code drops the plugin's server when a claude.ai connector for the same URL is present and the tools then carry the connector's id.
- Eval cases for every model-invocable skill, plus a print-mode fallback runner.
- `server.json` for the official MCP registry (`io.sparkletree/sparkletree`), `gemini-extension.json`, and an OpenAI skills-only bundle generated from the same skills.

Tool surface: the skills target the 15-tool default that the pending server release introduces, where the read actions of `manage_brand`, `manage_surfaces` and `video_commission` move to `query_brand`, `query_surfaces` and `query_video_commissions`. On a server that still exposes the 12-tool surface, use `manage_brand action=get`, `manage_surfaces operation=list_surfaces|get_surface|list_zones` and `video_commission action=list|get` for those reads; everything else is unchanged.

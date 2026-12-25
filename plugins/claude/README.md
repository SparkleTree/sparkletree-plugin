# SparkleTree plugin

This plugin lets Claude and other AI assistants work in your SparkleTree workspace. It connects the assistant to the SparkleTree MCP server and teaches it how the workspace fits together: it adds, imports, edits and deletes products, stores small local files and files from a link, sets up your brand book, brand page and brand site, writes a campaign plan for your approval, generates and reviews variants, designs custom campaign ads or picks a ready-made template, renders videos, proposes social post schedules, publishes to your brand page, website and screens, writes the SparkleTree web components into your codebase, and reads back what performed. It asks before anything that spends credits, goes live or deletes, and everything runs under your own account and role.

SparkleTree is a one-stop shop for building, managing and promoting your business online. It helps you establish your brand, create your web presence, improve how you appear in search and AI tools, and launch targeted marketing campaigns, all from one connected system. It then distributes those campaigns across every channel: websites and socials, digital signage and DOOH screens, kiosks, print and QR codes, and live streams, including NDI, with delivery across screen networks. More at https://sparkletree.io.

You need a SparkleTree workspace. Create one at https://app.sparkletree.io/sign-up; the connection cannot create it for you.

## What you can ask

- "Show me what's in my SparkleTree workspace: which campaigns are live and what's my top performer this week?"
- "Import the product at https://example.com/products/aurora-lamp and draft a campaign plan for it. Show me the plan before generating anything."
- "How did my campaigns perform in the last 7 days? Which variant is winning, and what one change would you make?"
- "Give the ad in my spring campaign its own design that matches my website, and show me a preview before it goes live."
- "Change the opening hours on my brand page to 8 to 18 on weekdays and show me the draft before it goes live."
- "Each morning at 6, scan the internet for the day's dominant meme and rewrite the hero body of my Aurora Lamp campaign to make a joke about it. Show me the first one before it goes live." (`/sparkletree:adapt` does this; the schedule runs in your host, the change costs no credits, and every run reports old versus new.)

## Install

### Claude Code

```
/plugin marketplace add https://gitlab.com/sparkletree/sparkletree-plugin.git
/plugin install sparkletree@sparkletree
```

The full GitLab URL is required; the `owner/repo` shorthand only resolves GitHub. Then `/mcp`, choose sparkletree, and sign in with your SparkleTree account in the browser. Run `/sparkletree:setup` for a guided first half hour.

### Claude.ai and Claude desktop

Customize, Plugins, Add, Add marketplace, Add from a repository. Paste `https://gitlab.com/sparkletree/sparkletree-plugin.git`, choose the "Use" row that appears, and press Sync. The `sparkletree` plugin then shows under Browse for that marketplace; install it there. The MCP server inside the plugin asks you to sign in with your SparkleTree account on first use.

## What is in the plugin

| Part | What it does |
|---|---|
| MCP server `sparkletree` | `https://app.sparkletree.io/api/mcp`, 17 tools: read tools for campaigns, products, stored files, surfaces, brand, analytics, video and social post schedules, and the matching write tools, which create, change, publish, deploy and delete, plus `generate_campaign`, `render_video` and `upload_asset`. Reads are marked read-only. Social posts are proposed as a schedule; a person approves it before anything is posted. |
| Skill `sparkletree` | How to work in a workspace: which workspace you are in, read before write, confirm before publish, deploy, delete or credit spend, and which skill fits the request. |
| Skills `launch-campaign`, `products`, `brand`, `campaign-design`, `review-variants`, `analytics`, `status`, `video`, `surfaces-and-embed`, `adapt`, `agency-workspaces`, `troubleshoot-connection` | One job each: product URL or goal to a live link; products, photos and file uploads; brand book, voice, brand page and brand site; custom campaign designs, templates, design checks and design video; variant critique; results and reports; what is live and running; video renders from campaigns and templates; website, React SDK, screens and QR; a one-sentence live change, once or on a schedule; several client workspaces; connection problems. The model loads them when a request fits; you can also type `/sparkletree:<name>`. |
| Commands `/sparkletree:setup`, `/sparkletree:launch` | Guided first half hour, and a launch from a product URL or a goal. Meant to be typed; the model may also load them when a request fits. |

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
- Setup and troubleshooting: [SETUP.md](https://gitlab.com/sparkletree/sparkletree-plugin/-/blob/main/SETUP.md)
- Support: support@sparkletree.io
- Rate limit: 120 requests per minute per connection.

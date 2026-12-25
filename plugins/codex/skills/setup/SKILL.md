---
name: setup
description: First-run setup for the SparkleTree plugin. Account, sign-in, orientation reads and a first campaign.
---

# Set up SparkleTree

Walk the user from a fresh install to a first campaign. Ask one question at a time. Do not spend credits without a yes.

## 1. Account

Ask whether they have a SparkleTree workspace. If not: https://app.sparkletree.io/sign-up creates the account and the onboarding flow creates the workspace. The connection cannot create either. Wait until they have one.

## 2. Connect

The plugin already declares the server (`https://app.sparkletree.io/api/mcp`). Ask the user to authenticate the sparkletree MCP server in their host (or add the SparkleTree connector if installing skills only) and complete the browser sign-in. If the tools are still absent afterwards, start a new session; MCP servers load at session start.

## 3. Orientation

Run these and report in four lines:

1. `get_platform_info` `topic: "organization"`: workspace name, plan, counts.
2. `get_platform_info` `topic: "tool_profiles"`: which tools this connection serves.
3. `query_products` `action: list` (limit 5) and `query_campaigns` `action: list` (limit 5).
4. `query_brand` `action: get`: is the brand book filled?

## 4. First thirty minutes

Offer, in this order, and do only what the user picks:

1. Brand book empty: the `brand` skill from their website. Admin role needed.
2. No products: the `products` skill (import from a URL with paid inference, or create by hand with a photo).
3. First campaign: the `launch-campaign` skill. The campaign plan is shown before anything is generated.
4. Where it runs: publishing puts it on the brand page; the `surfaces-and-embed` skill for a website, screen or QR.

## 5. What to remember

Tell the user, once: reads are free; publish, deploy, delete and anything that generates or renders asks first; image credits come from the workspace’s monthly pool and video renders have daily limits; everything runs under their own account and role; removing the connector or the plugin ends access.

Point to the `launch` skill, the `analytics` skill, the `status` skill, the `adapt` skill (a one-sentence live change, once or on a schedule), the `products` skill (products and photos), the `campaign-design` skill (a custom campaign design) and, if something fails, the `troubleshoot-connection` skill.

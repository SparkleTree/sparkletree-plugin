---
name: agency-workspaces
description: SparkleTree operations across several client workspaces. One signed-in connection per workspace, confirm the workspace before every batch, roles and revocation. Use when an agency manages more than one SparkleTree workspace, reports across clients, or asks about switching workspace.
---

# Agency and multi-workspace operations

One MCP connection is bound to one workspace. There is no cross-workspace query and no way to switch inside a session. The expensive mistake in agency work is publishing into the wrong client; every rule below exists to prevent it.

## Connections

- One connector entry per client workspace, each signed in through the host's own SparkleTree sign-in as a user who belongs to that workspace. Name them by client.
- The sign-in happens in the browser, between the person and SparkleTree; nothing about it passes through the chat.

## Scope check, every batch

Before the first write in any batch, and again after any switch:

1. `get_platform_info` `topic: "organization"`.
2. Echo the workspace name to the user in the same message as the plan.
3. Only then run the recipe (launch, review, analytics, video) for that workspace.

Never infer the workspace from memory or from the campaign names you saw earlier.

## Roles

Connections inherit the signed-in user's role: admin, editor, member or viewer. A reporting connection should belong to a viewer; a publishing connection to a member or editor (surfaces need editor); brand writes and publishing Squid designs need an admin. Demoting or removing the user cuts every connection they made.

## Cross-client reporting

Run the digest (the `analytics` skill, or the `sparkletree` skill plus `query_analytics`) once per connection and merge client-side. Label every number with its workspace. Impressions and Reach stay separate per workspace; do not sum Reach across workspaces, sessions are per site.

## Revocation

Remove the connector in the client; access ends at the next call. A workspace admin can also change the user's role or remove the member in SparkleTree.

## Rate limits

120 requests per minute per connection. Fan-out across workspaces means separate connections and separate budgets; a `429` on one connection does not affect another. Back off exponentially on `429`.

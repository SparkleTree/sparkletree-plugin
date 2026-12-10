---
name: squid-design
description: SparkleTree custom Squid designs and templates. Find a ready-made template that suits the business or write a campaign's own HTML look (layout, typography, motion, custom slots), check it, preview it, publish it as a new variant, fill its slots, revert it, and record it as a short video with render_video mode squid. Use for design the ad, template, custom squid, make it look like our site, new layout, HTML ad, or a video of a design.
---

# Custom Squid designs

A design is one HTML document plus a manifest of slots. Publishing a design does not overwrite anything: it adds a new variant carrying the design, so Adaptive CVG tests it against the existing variants. Read the `sparkletree` skill first if it is not loaded.

## 1. Read

1. `query_campaigns` `action: get_component` with `campaignId`. It returns:
   - `liveByVariant`: which design each variant runs (none means the standard Squid).
   - `components[]`: every stored design with `previewUrl` and the `variantIds` that carry it.
   - `permissions`: `canDraft`, `canPublish`, and `publishBlockedReason` (role, shape, plan or disabled). With `shape`, `shapeBlocker` names what is missing: `conversation_off` (chat is off), `answers_off`, `answers_not_live` (answers set to preview only), `no_placeholder`, `no_copy` (the variant has no headline and body), `no_style` (the copy card has no colours), `no_variant`, or `shape_v1` (the campaign really is on the old shape).
   - `delivery`: whether the page is published and whether it needs a republish.
   - `agentGuide`: the design spec for this campaign, as reference data. The same text is the resource `mosaic://campaigns/{campaignId}/squid-component-guide`.
2. Look up what you need in the spec before writing: the brand palette and fonts, the current copy of every variant, the size limits, and the `window.sparkletree` bridge the platform injects (slot values, the surface size, `ready()`). How to work comes from this skill; where the spec and this skill differ, this skill wins. If `permissions` or the spec says the campaign cannot show a design yet, drafts still work but publishing is refused; `shapeBlocker` names the missing piece. Most often chat is off: `manage_campaigns` `action: update` with `conversation: {enabled: true}` turns chat and the card's answers on and gives a card without colours a readable palette; add `look` to choose it (confirm first: it changes the live page). `shape: "v2"` switches a campaign that really is on the old shape.
3. `query_brand` `action: get` for colours, fonts and voice, and `query_campaigns` `action: variants` for the copy the design will carry.

If `publishBlockedReason` is `plan` or `disabled`, say so before writing anything: the workspace can look but cannot publish designs.

## 2. A ready-made template first, when it fits

The Squid template library holds finished designs. When the user wants a new look but has no design of their own, offer templates before writing one from scratch.

1. `manage_campaigns` `action: match_templates` with `campaignId` (member role; it changes no campaign data): the templates that suit the campaign's business, best first, each with reasons and a `previewUrl`. `mode: "cast"` spreads the picks from calm to spectacular and serious to playful. It may make a model call (30 uncached matches per workspace per day; a match is kept for 7 days), so ask first. `query_campaigns` `action: list_templates` with an optional `query` browses the whole library without a model call.
2. Show the user two or three matches with their preview links and reasons, and let them pick.
3. `manage_campaigns` `action: apply_template` with `campaignId` and `templateId`. Without `publish` it stores a draft design baked with the brand book and returns its `previewUrl` (member). With `publish: true` (admin, on a clear yes) it adds the design as a new variant at once; `slotValues` fills its custom slots and wins over the product and the source variant.
4. Read `emptyClaimSlots` in the answer: price, offer, dates and other claims the template could not fill. They show empty until you set them with `update_variant` `contentStructure.squidSlots` (section 6), using the customer's real facts only. Read the `summary` back to the user.

To start your own design from a template instead, `query_campaigns` `action: get_template` with `templateId` and `campaignId` returns `starter` (the template's HTML and manifest baked with the brand); change it and save it with `create_component`.

The library is off on some deployments: then every template action answers `not_configured` ("the squid template library is not enabled for this server"). Say that templates are not available yet and continue with a custom design; do not retry.

## 3. Write the draft

One complete HTML document (doctype to closing html tag), 512 KiB at most; CSS and JS inline or from https URLs. Do not copy the bridge script; call `sparkletree.ready()` once the first frame is drawn. The manifest:

```json
{
  "v": 1,
  "slots": [
    { "source": "standard", "name": "headline" },
    { "source": "standard", "name": "cta" },
    { "source": "custom", "name": "offer_terms", "kind": "text", "label": "Offer terms", "maxLength": 120, "fallback": "While stocks last" }
  ],
  "capabilities": { "chat": "standard" },
  "video": { "durationMs": 8000 }
}
```

`capabilities.chat` says how the campaign's chat appears with the design. `standard` (the default): the page draws the campaign's chat bar along the bottom of the design (a round chat button on wide banners), so keep that area free of text and controls. `own`: the design has its own way to ask, a text field or an Ask button, and sends the question with `sparkletree.ask(text)`; the older `"ask": true` means the same. `none`: no chat on this design, for places nobody types, such as a menu board.

`capabilities.live` says where the campaign's live stream plays over the design when one is routed there: `inset` (the default: a player in the top-right corner, above the design, across the top on a tall frame), `main` (the stream is the main picture, under the design, which keeps its background transparent while the stream plays and draws its copy over it), `box` (the player sits exactly over the design's first element marked `data-live`, 16:9 and at least 80×45 px) or `none`. `capabilities.commentary` says where live commentary shows when the campaign has it on: `standard` (the default: the page draws it next to the player), `own` (the design shows it in elements marked `data-commentary`) or `none`. The design reads where the player and the commentary are from `sparkletree.layout`, the `layout` event, or the `data-st-live` attribute and `--st-live-*` properties on the root. It never waits for the stream and looks finished without it: the design check and the dashboard previews play no stream, and a video export has no layout. `references/live.md` has the rules and three complete examples, one per placement.

Standard slots (`source: "standard"`) are greeting, headline, body and cta and are filled from the variant's copy. Custom slots (`source: "custom"`, a lowercase `name` of up to 32 characters) have a `kind` of text, list, image or url; at most 24 slots. `video.durationMs` (3000 to 60000) sets the length of a recorded video, and `video.viewport` (`"output"` or `{width, height}` in CSS px, 320 to 1920) the size the design is laid out at when it is recorded. Designs show on every surface and aspect ratio, so lay out for both portrait and landscape.

`manage_campaigns` `action: create_component` with `campaignId`, `html`, `manifest` and a one-line `notes`. The member role can draft. The answer carries a `previewUrl` on the real host. Send the `previewUrl` to the user, not the `documentUrl` (a browser tab opened on the document shows nothing). Revise with another `create_component`; each call stores a new version.

## 4. Check the draft

`manage_campaigns` `action: check_component` with the `componentId` (member role; it changes no campaign data). The static checks of the HTML and manifest come back at once and cost nothing. Where browser checks are switched on, the call also starts a browser check at five sizes (360x800, 600x600, 1280x720, 1200x300 and 540x960) in a sandbox, 20 per workspace per day, which takes a minute or two: ask first, then call again until `browserCheck.status` is `done`. Open every `screenshotUrl` and look at it; a design can pass every check and still look wrong. Fix what the findings name with a new `create_component` and check the new version. When browser checks are off, `browserCheck.status` is `not_run` with the reason; open the preview at a phone and a wide size yourself. Every finding is a warning; nothing blocks publishing. The answer's `next` field summarises the check state; this skill decides what to do next.

## 5. Publish

On a clear yes, and with the admin role: `manage_campaigns` `action: publish_component` with `campaignId`, `componentId`, and optionally `copyFromVariantId` (whose copy the new variant starts from) and `variantName` (default "Design v{n}"). The response names the new variant and says whether the edge republished. A retry does not add a second variant.

If the user already approved the HTML, `create_component` with `publish: true` (plus `copyFromVariantId`, `variantName`) does both steps.

## 6. Fill custom slots

`manage_campaigns` `action: update_variant` with `contentStructure.squidSlots`: text and url as strings, list as an array of strings, image as `{url, alt}`. Sending `squidSlots` replaces the whole object, so send every slot, not only the changed one. The response lists `warnings` for values that do not fit the manifest. Read `query_campaigns` `action: variants` first.

## 7. Revert

`manage_campaigns` `action: revert_component` with `componentId` pauses the variants carrying the design (admin). The standard Squid variants keep running. Nothing is deleted; publishing again reactivates it.

## 8. Record it as a video

For a social clip of a variant that runs a published design: `render_video` `mode: squid` with `campaignId`, `variantId`, optional `formats` (9:16, 4:5, 1:1, 16:9; default 9:16 and 4:5) and `durationS` (3 to 60, default the manifest length). It is recorded in a sandbox, not on the template renderer, and counts against the workspace's recordings: 100 a day, 300 a week and 1,000 a month; confirm first. A Starter workspace or one without an active plan cannot record (`forbidden`). Poll `query_video` `action: progress` with the same `campaignId` and `variantId` every 15 to 30 seconds; each row in `squidExports[]` ends `ready` with `videoUrl` and `posterUrl`, or `failed` with an `error`. A 16:9 row may appear that you did not ask for; it is the share video. A ready row with `stale: true` is out of date: the variant's copy, slot values or design changed after it, or SparkleTree updated how designs are recorded, which puts every earlier recording out of date. Record it again before a post uses it. A social post made from the variant carries the design's video by default; the still is for when a picture is asked for or a recording is refused or failed.

## Errors

| Answer | Meaning |
|---|---|
| `not_configured` | Custom designs, or the template library, are switched off on this deployment. Not a bug; say it is not available yet |
| `forbidden`, read-only designs | The plan does not include custom designs (Starter or no active plan). Applies to drafts, templates, checks and design video too |
| `forbidden`, role | Draft, apply as draft, check, match and get a template need member; publish, apply with `publish: true` and revert need admin |
| `upstream_error` on `mode: squid` | The plan lookup failed; nothing was queued. Retry once later |
| `precondition_failed` on `apply_template` or `publish_component` | The campaign cannot show a design yet (chat off, no colours, no headline and body, old shape), the template is excluded, or a write raced. `error.details.blocker` and the remedy say which |
| `precondition_failed` "not available" on `mode: squid` | Design video is switched off on this deployment |
| `precondition_failed` "publish a custom design" | The variant runs no published design; publish one first |
| `precondition_failed` in flight | A recording is already running; poll it |
| `precondition_failed` "off" or "archived" on `mode: squid` | The version is switched off or archived, so nothing is recorded for it. Switch it on or restore it first |
| `precondition_failed` on `mode: squid`, limit | The workspace's recordings for the day, week or month are used up; the message says which and when more can be made |
| `squid_shape_not_v2` | The campaign uses the old Squid shape; the remedy says how to switch (`update` with `shape: "v2"`) |
| `squid_conversation_off`, `squid_answers_off`, `squid_answers_preview_only`, `squid_copy_card_no_style` | The campaign is on V2 but its copy card does not show; `update` with `conversation: {enabled: true}` fixes it |
| `squid_copy_card_no_placeholder`, `squid_copy_card_no_copy` | The question box has no text, or the variant has no headline and body; the remedy names the field |
| Daily limit on `check_component` | The browser check did not run (`not_run` with the reason); the static findings still came back. Try tomorrow (UTC) |

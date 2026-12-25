---
name: video
description: Render a SparkleTree video, reel or still from campaign copy or a video template. For an exact recording of a published design, see the campaign-design skill.
---

# Video

Each workspace gets 50 template renders and stills combined per day, plus 50 campaign renders. One campaign render covers one variant. For a recording of a published design, see `campaign-design`.

## 1. Pick the source

- "From my best campaign": `query_analytics` `action: cvg_dashboard` for the window the user cares about; name the winning campaign and variant with the evidence (sessions, CTR (sessions)). Low sessions means say so.
- "From this campaign": `query_campaigns` `action: get`.
- Check for an existing render first: `query_video` `action: renders` with `campaignId`. A `status: ready` render with a `videoUrl` may already answer the request.

## 2. Free reads

`query_video` `action: templates` lists the templates (logo-reveal, kinetic-promo, lightscribe). Pass `templateId` to expand one to its props schema, example props and example output. For a campaign render the template is `kinetic-promo`: headline, subheadline and body become beats, `cta.text` the CTA, brand colours the palette. All templates cap at 30 seconds.

## 3. Preview a frame

Before any final render, show the user a still: `render_video` `mode: still` with `templateId`, `props`, optional `atSeconds`. Returns an image URL. For a template render, `quality: "draft"` is the next step up. Both count toward the same daily limit.

## 4. Confirm, then render

Confirm the source, aspect ratio and quality with the user. Mention the daily cap if it affects the request. Then choose the matching mode.

- `render_video` `mode: campaign` with `campaignId`, optional `variantId` (one variant, otherwise up to four active variants), `aspect` (16:9 default, 9:16, 1:1), `quality` (draft or final). Returns one `campaignVideoRenderId` per variant.
- A variant that runs a custom campaign design is recorded with `mode: squid` instead; see the `campaign-design` skill section 8.
- `render_video` `mode: video` with `templateId`, `props`, `quality`, optional `fileName`. Returns `renderId` and `bucketName`.

## 5. Poll and report

`query_video` `action: progress` with `campaignVideoRenderId`, or with `renderId` and `bucketName` for ad hoc renders. Progress is 0 to 1; done returns the download URL and size. Poll every 15 to 30 seconds; do not start a second render because the first is still running. Report the URL, duration, aspect and which variant it came from.

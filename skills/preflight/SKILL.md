---
name: preflight
description: Use before something ships, when the user says "preflight", "check this before launch", "sanity check this page" or "which version should we ship", or has just built or changed a landing page, pricing page, headline set, post or email. Runs a quick Thesia check on a simulated audience and returns a go, change or hold call with a brief.
---

# Preflight with Thesia

A preflight is a short, cheap check on a simulated audience before the user publishes something. It ends with one call (go, change or hold) and a brief the user can act on. Results come from a simulated audience, so present them as predictions and say so.

Use the `thesia` skill for the details of each tool.

## 1. Find out what is shipping

Ask only for what is missing:

- The thing to check: a URL, 2 to 5 copy variants, a post or email, or image creatives.
- Who it is for, as a market (such as `Romania`) or a saved audience.
- The action it should drive, such as signing up or buying.

If the user has a single version of the copy, ask for an alternative or offer to draft one or two so the read has something to compare against.

## 2. Run the smallest check that answers it

- **Copy, headlines or two versions of a page:** `thesia_read` with the variants, `market`, `where` and `target_action`.
- **One live page:** `thesia_audit_site` with the URL and `scope: {"mode": "page", "value": "<the same URL>"}`. Use the default number of visitors.
- **A post or email:** `thesia_estimate` (kind `post`), then `thesia_simulate_post` once the user accepts the cost.
- **Banners or thumbnails:** `thesia_compare_creatives`, which quotes the cost before spending.

Run a read and a page audit together when the user is shipping both new copy and a new page.

## 3. Collect and brief

Collect any `running` result with `thesia_get_result`, then call `thesia_get_brief` for each finished run. A read has no stored brief kind of its own; pass it as `kind: "study"` with its run id.

## 4. Give the call

Answer in this shape, in plain words:

1. **Call:** go, change or hold.
2. **Why:** the two or three findings that drive it, each tied to what the simulated audience did.
3. **Fix first:** the changes to make before shipping, most important first.
4. **Caveat:** these are predictions from a simulated audience. For a high-stakes launch, confirm the winner with real users.

Offer `thesia_share_result` if the user wants to send the brief to someone.

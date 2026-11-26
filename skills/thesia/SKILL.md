---
name: thesia
description: Use when the user wants to test copy, a web page, a price, a concept, a social post, an email, image creatives or a video on a simulated audience with Thesia, or asks for a Thesia read, audit, study, brief or share link. Covers picking the right Thesia tool, checking cost first, collecting results and handing back a decision brief.
---

# Using Thesia

Thesia predicts how an audience would react to something before it reaches real people. Every result comes from a simulated audience. Say so when you report results, and never present them as feedback from real users or survey data.

All tools come from the `thesia` MCP server. The first call asks the user to sign in with their Thesia account.

## Pick the tool

| The user has | Call |
|---|---|
| 2 to 5 headlines, lines of copy, pages, images or videos to compare quickly | `thesia_read` |
| One page to check for friction | `thesia_audit_site` |
| A decision in plain words, such as "29 or 39 euros?" | `thesia_plan_study` |
| A known research method and its inputs | `thesia_list_capabilities`, then `thesia_run_study` |
| Copy variants that need a deeper test than a read | `thesia_test_copy` |
| A social post or email before it goes out | `thesia_simulate_post` |
| Banners or thumbnails to compare | `thesia_compare_creatives` |
| A video ad or clip | `thesia_pretest_video` |
| One open question for a single simulated person | `thesia_ask_audience` |

When unsure what a workspace can run, call `thesia_list_capabilities` first. Do not guess method ids or enum values.

## Instant reads

`thesia_read` is the fastest and cheapest answer. Pass 2 to 5 `variants` and a `market` as a place name or country code (for example `Romania` or `RO`; the default is the United States). Set `where` (such as `Landing page` or `Paid ad`) and `target_action` (such as `Sign up`) when the user gives them. Reads count against the plan's monthly read allowance.

Report each variant's predicted action rate, its lift over the control and which groups favor it.

## Page audits

`thesia_audit_site` checks one page. Always pass `scope: {"mode": "page", "value": "<the same URL>"}` so simulated visitors stay on the page the user gave. Without it, visitors may move across the whole domain. Pass `audience`, `focus` or `objective` when the user names them. Leave `num_agents` at its default unless the user asks for more, and quote a bigger audit with `thesia_estimate` (kind `audit`) first.

Audits look at a single page. They do not log in, fill forms or walk a multi-step checkout.

## Cost before spending

- Call `thesia_estimate` before a study, copy test, post simulation or larger audit. It is free and runs nothing.
- `thesia_plan_study` stops at `needs_price_confirmation`. Show the user the quoted cost and wait for a yes before calling `thesia_confirm_study` with `accept_sessions` set to that figure.
- If a tool says the plan's limit was reached, tell the user plainly and stop retrying.

## Collect results

Most runs outlive one tool call and come back with status `running` and an id. That is normal. Call `thesia_get_result` with the `kind` and `id` from the run's `next` hint. Wait between checks rather than calling it in a tight loop.

## Deliver a brief

Do not stop at raw numbers. When a run finishes, call `thesia_get_brief`:

- `kind: "study"` with the run id for a study, copy test, plan or read
- `kind: "audit"` with the audit's `reportId` (not the `job_id`)
- `kind: "post_simulation"` with the simulation id

Briefs are stored, so calling it again is free. Pass `language` (for example `ro`) for a brief in another language.

If the user wants to send the result to someone, call `thesia_share_result`. The link is public to anyone who has it, so tell the user that. Pass `expires_in` or `password` for a private, expiring link.

## History

`thesia_list_runs` finds earlier runs. Check it before re-running something the user already ran. `thesia_cancel` stops a run started by mistake.

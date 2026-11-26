# Thesia for Claude Code

Thesia lets Claude test copy, pages, prices, posts, emails, image creatives and video on a simulated audience before they reach real people. Every finished run becomes a short decision brief you can act on or share.

Results are simulations of predicted behavior. Use them to decide what to ship and what to test with real customers.

Made by [Aetherya](https://aetherya.ai).

## Install

In Claude Code:

```
/plugin install thesia --marketplace aetherya-ai/thesia-claude-plugin
```

The plugin connects to Thesia's hosted server at `https://mcp.aetherya.ai/mcp`. The first time Claude uses a Thesia tool, a browser window asks you to sign in with your Thesia account. You can also run `/mcp` and choose `thesia` to sign in straight away.

You need a Thesia account. Create one at [thesia.aetherya.ai](https://thesia.aetherya.ai).

## What you can ask

| Ask Claude | What Thesia runs |
|---|---|
| "Read these three headlines for first-time buyers in Romania." | An instant read: each variant's predicted action rate, its lift over the control and which groups favor it. |
| "Audit our pricing page." | Simulated visitors tour that one page and report where they hesitate, get confused or drop off, with fixes. |
| "Should we price the plan at 29 or 39 euros?" | Thesia designs a study, quotes the cost and runs it once you approve. |
| "Simulate this LinkedIn post before I publish it." | Predicted engagement, sentiment and representative reactions. |
| "Which of these two banners works better?" | A creative comparison on the images. |
| "Give me the brief and a link I can send to my cofounder." | A plain-language decision brief and a share link. |

Audits look at one page at a time. They do not log in, fill forms or walk a multi-step checkout.

## Skills

- **thesia** helps Claude pick the right Thesia tool, check the cost first, collect results and hand back a brief.
- **preflight** runs a quick check before something ships and answers with go, change or hold, plus the fixes to make first.

## Cost

Instant reads count against your plan's monthly read allowance. Audits, studies and other runs use simulation sessions from your plan. For a study, Claude quotes the cost first and nothing is spent until you approve it.

## Data and privacy

Thesia receives only what a tool call sends: the URL, copy, audience description or files you choose to test. It does not read your Claude conversations, memory or other files. See section 15 of the [Thesia Privacy Policy](https://thesia.aetherya.ai/privacy#ai-assistants).

## Disconnect

Uninstall the plugin with `/plugin uninstall thesia`. To revoke access on Thesia's side, open Settings in the Thesia app, go to API & agent access > Connected apps and choose Disconnect next to Claude.

## Support

Docs: [thesia.aetherya.ai/docs/claude](https://thesia.aetherya.ai/docs/claude). Email: contact@aetherya.ai.

## License

MIT

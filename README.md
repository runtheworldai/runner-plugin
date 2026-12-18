<p align="center">
  <img src="assets/icon.png" alt="Runner" width="120" height="120">
</p>

# Runner AI by Run The World

**Business Super Intelligence: know how your business is doing, then move posts, leads, deals and ads.**

Runner gives you AI Super Advisors that know your business and keep it moving. This plugin brings Runner into Claude: ask in plain words, and get answers from your own business.

- **"How did this week go?"** Site visits and the searches that bring people in, ads and what they cost, open deals, revenue, and what needs you today, in a read that takes a minute.
- **"Plan next week's posts."** Posts for Instagram, Facebook, LinkedIn, Threads and TikTok, written in your voice and built on what did well before.
- **"What's waiting for me?"** Every draft that needs your OK, one line each, approved or sent back in a word.
- **"Who should I follow up with?"** The deals going quiet and the leads that showed interest, with a follow-up drafted for each.
- **"How are my ads doing?"** Spend and results across your ad accounts, and the budget change, pause or boost you want next.

## What's inside

| | |
|---|---|
| **Runner connector** | Runner's hosted MCP server at `https://app.runtheworld.ai/api/mcp/directory`. Nothing to install or run. |
| **business-check-in** | How the business is doing, in a few lines. |
| **social-media-posts** | Plan and draft a week or a month of posts. |
| **approvals** | Clear what's waiting for your OK. |
| **leads-and-deals** | Keep your pipeline and CRM moving. |
| **ads-results** | Read your ads and draft the next change. |

## Install

**Claude Code**

```
/plugin marketplace add runtheworldai/runner-plugin
/plugin install runner@runner-plugin
```

Then run `/mcp`, choose **runner** and sign in with your Runner account.

**Claude (web, desktop and mobile)**

In Settings → Connectors, add a custom connector with `https://app.runtheworld.ai/api/mcp/directory` and sign in with your Runner account. Step by step: [Use Runner in Claude and ChatGPT](https://www.runtheworld.ai/guides/use-runner-in-claude-and-chatgpt).

## Your account, your data

- You sign in with your own Runner account (OAuth). No key is stored in this plugin.
- A connection sees only the businesses your account can see in Runner.
- It reads your business's data in Runner: traffic and search, ads, posts, contacts, deals, revenue and your inbox.
- It writes only through what your connection is allowed to do: drafts, schedules and sends posts and follow-ups, and updates contacts, deals and notes. You decide in Runner what goes out on its own and what waits for your OK.
- Claude asks before each change. Disconnect whenever you like.

[Privacy](https://www.runtheworld.ai/privacy) · [Terms](https://www.runtheworld.ai/terms)

New to Runner? Start at [runtheworld.ai](https://www.runtheworld.ai).

## Support

team@runtheworld.ai

## License

[MIT](LICENSE)

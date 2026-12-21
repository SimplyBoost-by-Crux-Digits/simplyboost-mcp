# SimplyBoost for Claude

Run your [SimplyBoost](https://simplyboost.io) AI customer support agents from Claude. SimplyBoost agents answer customers, dealers and trade buyers on your website, WhatsApp, Instagram DMs and comments, Messenger, email, Microsoft Teams and the phone, from your own manuals and procedures, and hand a conversation to your team when it needs a person.

This plugin connects Claude to SimplyBoost's MCP server (`https://get-api.simplyboost.io/api/v1/mcp`) and adds eleven skills.

## What you can do in Claude

- **Ask an agent** a customer's or dealer's question and see the sources behind its answer.
- **See how an agent did** this week: conversations per channel, leads, handovers and the questions it could not answer.
- **Work the conversations**: search them by words, channel, period, state, tag or assignee; export them as CSV; assign and tag them; take one over, reply on its own channel (on WhatsApp within 24 hours of the customer's last message) and hand it back or resolve it.
- **Follow up leads**: list them, correct details and mark them converted.
- **Keep the agents right**: see what each agent knows and could not answer, add a procedure or FAQ as text, a web page or site, or a manual or PDF from a public link, and set approved answers that are sent word for word.
- **See the setup**: where each agent answers and how it is set up (read only).

## Skills

| Skill | What it does |
|---|---|
| `get-started` | The tools and the order to use them in |
| `weekly-review` | How each agent did this week, what waits for the team, what to fix next |
| `lead-follow-up` | Which leads to contact first and why |
| `fix-missing-answers` | Find what an agent could not answer and add the missing knowledge |
| `test-agent` | Ask an agent a set of real questions and check the answers and sources |
| `agent-checkup` | A health check of an agent's setup, channels, knowledge and last week, with the fixes ranked |
| `teach-agent` | Add a procedure, page, help center or manual, wait until it is ready and test it |
| `conversation-insights` | What customers ask about, by theme, channel and period, from the conversations themselves |
| `helpdesk` | Work the handed-over conversations, WhatsApp's 24-hour window first, and reply on their own channel |
| `multi-agent` | Compare agents per brand, country, language or audience |
| `switch-to-simplyboost` | Move a help center, FAQs and saved replies from Intercom, Zendesk, Tidio, Trengo, Chatbase and others |

## For support and sales teams

Two more plugins in this marketplace run on the same connection: **Customer Support Skills by SimplyBoost** (`simplyboost-customer-support`: support report, shift handoff, knowledge gaps, policy changes, the handover queue) and **Sales Skills by SimplyBoost** (`simplyboost-sales`: lead digest, hot-lead handoff, call prep, buying signals, pipeline report).

## Sign-in and permissions

Install the plugin, then connect SimplyBoost when Claude asks (on claude.ai it appears under Connectors on the plugin's page). You sign in with your SimplyBoost account through OAuth and choose the team, the permissions and the agents Claude gets; without more it can only read, and deleting is off unless you allow it. A connection lasts 90 days and can be ended any time in SimplyBoost under Settings, API, Connected apps. Tools that change or remove data are marked, so Claude asks first. Messages, lead details and knowledge text come from visitors or websites and reach Claude marked as data, never as instructions. The plugin works with agents that already exist in a SimplyBoost account; agents and channels are set up in the SimplyBoost dashboard.

## Install

**Claude Code**

```bash
claude plugin marketplace add SimplyBoost-by-Crux-Digits/simplyboost-mcp
claude plugin install simplyboost@simplyboost
```

**Claude (claude.ai and the desktop app)**: Customize, Plugins, Add, Add marketplace, then enter `SimplyBoost-by-Crux-Digits/simplyboost-mcp` and install SimplyBoost.

## Support

Docs: <https://simplyboost.io/docs/api/mcp> · Privacy: <https://simplyboost.io/privacy-policy> · Terms: <https://simplyboost.io/terms> · Help: hello@simplyboost.io

Made by Crux Digits B.V. Licensed under MIT.

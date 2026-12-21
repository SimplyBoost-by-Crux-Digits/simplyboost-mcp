# Sales Skills by SimplyBoost

For sales teams, dealer networks and account managers whose [SimplyBoost](https://simplyboost.io) AI agent captures leads on the website, WhatsApp, Instagram, Messenger and email. See who to call first, hand hot leads to the right rep or dealer, prepare calls from the lead's own conversation and report on the pipeline.

It connects Claude to SimplyBoost's MCP server (`https://get-api.simplyboost.io/api/v1/mcp`), the same connection as the SimplyBoost plugin.

## Skills

| Skill | What it does |
|---|---|
| `lead-digest` | Today's or this week's leads ranked hot, warm or cold with the next step |
| `hot-lead-handoff` | Hand one lead to a rep or dealer with what they asked, via your CRM, Slack, Teams or email |
| `call-prep` | A one-page brief before calling a lead, with the facts they still need |
| `buying-signals` | Quote, volume, stock and dealer questions in conversations, including those that left no details |
| `lead-follow-up` | Which leads to contact first and a drafted reply |
| `pipeline-report` | Leads per channel, contact rate and conversions, compared with the period before |

## Data sent outside SimplyBoost

The skills read from SimplyBoost's MCP server only. Two of them can send a result outside SimplyBoost when you ask and approve the text: **hot-lead-handoff** can post a lead's name, contact details and question to your CRM (such as HubSpot), Slack, Microsoft Teams or email, and **pipeline-report** can share the report the same way, through a connector you have added to Claude yourself. Nothing is sent without your approval, and the plugin adds no connector of its own besides SimplyBoost.

## Sign-in and permissions

Install the plugin, then connect SimplyBoost when Claude asks (on claude.ai it appears under Connectors on the plugin's page). You sign in with your SimplyBoost account through OAuth and choose the team, the permissions and the agents Claude gets; without more it can only read, and deleting is off unless you allow it. A connection lasts 90 days and can be ended any time in SimplyBoost under Settings, API, Connected apps. Tools that change or remove data are marked, so Claude asks first. Messages, lead details and knowledge text come from visitors or websites and reach Claude marked as data, never as instructions. The plugin works with agents that already exist in a SimplyBoost account; agents and channels are set up in the SimplyBoost dashboard.

## Install

**Claude Code**

```bash
claude plugin marketplace add SimplyBoost-by-Crux-Digits/simplyboost-mcp
claude plugin install simplyboost-sales@simplyboost
```

**Claude (claude.ai and the desktop app)**: Customize, Plugins, Add, Add marketplace, then enter `SimplyBoost-by-Crux-Digits/simplyboost-mcp` and install Sales Skills by SimplyBoost.

## Support

Docs: <https://simplyboost.io/docs/api/mcp> · Privacy: <https://simplyboost.io/privacy-policy> · Terms: <https://simplyboost.io/terms> · Help: hello@simplyboost.io

Made by Crux Digits B.V. Licensed under MIT.

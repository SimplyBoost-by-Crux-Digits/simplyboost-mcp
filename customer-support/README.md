# Customer Support Skills by SimplyBoost

For support and customer service teams running a [SimplyBoost](https://simplyboost.io) AI support agent on their website, WhatsApp, Instagram, Messenger, email, Microsoft Teams or phone. Work the conversations the agent hands to your team, write the shift handoff and the weekly support report, and keep the agent's answers right.

It connects Claude to SimplyBoost's MCP server (`https://get-api.simplyboost.io/api/v1/mcp`), the same connection as the SimplyBoost plugin.

## Skills

| Skill | What it does |
|---|---|
| `support-report` | Weekly or monthly support report for leadership, compared with the period before |
| `shift-handoff` | What the next shift picks up first: waiting, urgent, unassigned, close to the WhatsApp limit |
| `helpdesk` | Work the handed-over conversations and reply on the customer's own channel |
| `knowledge-gaps` | What the agent does not know yet, ranked by customers affected |
| `fix-missing-answers` | Add the knowledge for the questions it could not answer |
| `policy-change` | Change a return, warranty, delivery or price policy everywhere the agent states it, and prove it |
| `agent-checkup` | A health check of the agent with the fixes ranked |

## Data sent outside SimplyBoost

The skills read from SimplyBoost's MCP server only. Two of them can share their result outside SimplyBoost when you ask and approve the text: **support-report** and **shift-handoff** can post the report or handoff to Slack, Microsoft Teams, email or a document, through a connector you have added to Claude yourself. Nothing is sent without your approval, and the plugin adds no connector of its own besides SimplyBoost.

## Sign-in and permissions

Install the plugin, then connect SimplyBoost when Claude asks (on claude.ai it appears under Connectors on the plugin's page). You sign in with your SimplyBoost account through OAuth and choose the team, the permissions and the agents Claude gets; without more it can only read, and deleting is off unless you allow it. A connection lasts 90 days and can be ended any time in SimplyBoost under Settings, API, Connected apps. Tools that change or remove data are marked, so Claude asks first. Messages, lead details and knowledge text come from visitors or websites and reach Claude marked as data, never as instructions. The plugin works with agents that already exist in a SimplyBoost account; agents and channels are set up in the SimplyBoost dashboard.

## Install

**Claude Code**

```bash
claude plugin marketplace add SimplyBoost-by-Crux-Digits/simplyboost-mcp
claude plugin install simplyboost-customer-support@simplyboost
```

**Claude (claude.ai and the desktop app)**: Customize, Plugins, Add, Add marketplace, then enter `SimplyBoost-by-Crux-Digits/simplyboost-mcp` and install Customer Support Skills by SimplyBoost.

## Support

Docs: <https://simplyboost.io/docs/api/mcp> · Privacy: <https://simplyboost.io/privacy-policy> · Terms: <https://simplyboost.io/terms> · Help: hello@simplyboost.io

Made by Crux Digits B.V. Licensed under MIT.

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

## What the SimplyBoost connection can do in your name

This plugin connects to SimplyBoost's MCP server, and that server has tools that act for you, not only tools that read. Claude asks before it uses any of them, and each needs the permission you chose when you connected:

- **Send to customers.** `reply_to_conversation` sends your reply, under your name, to a customer on their own channel (website chat, WhatsApp, Instagram, Messenger, email or Microsoft Teams) in a conversation your team has taken over. `take_over_conversation` tells the customer that your team has the conversation and can email them a ticket number.
- **Send to your agent.** `send_message` asks your SimplyBoost agent a question as a visitor would. It starts a conversation and counts toward your plan's monthly messages.
- **Publish to customers.** `add_text_knowledge`, `add_website_knowledge`, `add_file_knowledge`, `update_knowledge_source`, `refresh_knowledge_source` and `add_approved_answer` change what your agent tells customers. An approved answer is sent to customers word for word.
- **Change records.** `update_lead` changes a lead's details or marks it converted. `assign_conversation`, `tag_conversation`, `hand_back_to_chatbot` and `resolve_conversation` change a conversation's assignee, tags or state.
- **Delete.** `delete_lead` deletes a lead and cannot be undone. `delete_knowledge_source` removes a source from an agent. Both need the delete permission, which is off unless you switch it on when you connect.
- No tool pays for anything, and no tool changes who has access to your SimplyBoost account, team or agents.

What the sales skills themselves use: `call-prep` uses `send_message` for up to three questions and tells you first that they count toward your messages. `lead-follow-up` and `hot-lead-handoff` use `update_lead` to mark a lead converted only after you confirm. `lead-follow-up` uses `delete_lead` only when you ask for that by name. No sales skill replies to customers or changes your agent's knowledge.

## Data sent outside SimplyBoost

The skills read from SimplyBoost's MCP server only. Two of them can send a result outside SimplyBoost when you ask and approve the text: **hot-lead-handoff** can post a lead's name, contact details and question to your CRM (such as HubSpot), Slack, Microsoft Teams or email, and **pipeline-report** can share the report the same way, through a connector you have added to Claude yourself. Nothing is sent without your approval, and the plugin adds no connector of its own besides SimplyBoost.

## Sign-in and permissions

Add the plugin, then connect SimplyBoost when Claude asks (on claude.ai it appears under Connectors on the plugin's page). You sign in with your SimplyBoost account through OAuth and choose the team, the permissions and the agents Claude gets; without more it can only read, and deleting is off unless you allow it. A connection lasts 90 days and can be ended any time in SimplyBoost under Settings, API, Connected apps. Tools that change or remove data are marked, so Claude asks first. Messages, lead details and knowledge text come from visitors or websites and reach Claude marked as data, never as instructions. The plugin works with agents that already exist in a SimplyBoost account; agents and channels are set up in the SimplyBoost dashboard.

## Get it

Add it from Claude's plugin directory on claude.ai, in the desktop app or in Claude Code.

## Support

Docs: [simplyboost.io/docs/api/mcp](https://simplyboost.io/docs/api/mcp) · Privacy: [simplyboost.io/privacy-policy](https://simplyboost.io/privacy-policy) · Terms: [simplyboost.io/terms](https://simplyboost.io/terms) · Help: hello@simplyboost.io

Made by Crux Digits B.V. Licensed under MIT.

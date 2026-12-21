# SimplyBoost MCP server

Connect Claude, Cursor, VS Code or your own agent to [SimplyBoost](https://simplyboost.io), the AI
support and knowledge platform. Ask your AI agents questions, read and answer the conversations they
handed to your team, follow up leads, and keep their knowledge current, all from your assistant.

![SimplyBoost MCP server: your AI support agents inside your AI assistant](screenshots/1-hero.png)

This is a hosted (remote) server. There is nothing to install or run:

```
https://get-api.simplyboost.io/api/v1/mcp
```

Transport: Streamable HTTP. Sign-in: OAuth 2.1 (your assistant opens a SimplyBoost consent screen),
or an API token sent as `Authorization: Bearer sb_live_…`. The Growth, Pro and Enterprise plans
include it, and a team owner connects it. During the free trial you can connect by signing in
(not with a token): the connection can read, ask your agents, work conversations and add
knowledge, up to 500 tool calls a day. Full guide: <https://simplyboost.io/docs/api/mcp>.

## Connect

**Claude** (claude.ai and the desktop app): Settings → Connectors → Add custom connector, paste the
address above, then sign in.

**Claude plugins**, all three on the same server:

- **SimplyBoost** ([`claude/`](./claude)): eleven skills, including an agent checkup, teaching an agent, conversation insights, the helpdesk queue, comparing agents and switching from another tool.
- **Customer Support Skills by SimplyBoost** ([`customer-support/`](./customer-support)): support report, shift handoff, knowledge gaps, policy changes, helpdesk.
- **Sales Skills by SimplyBoost** ([`sales/`](./sales)): lead digest, hot-lead handoff, call prep, buying signals, pipeline report.

Claude Code:

```bash
claude plugin marketplace add SimplyBoost-by-Crux-Digits/simplyboost-mcp
claude plugin install simplyboost@simplyboost
claude plugin install simplyboost-customer-support@simplyboost
claude plugin install simplyboost-sales@simplyboost
```

On claude.ai and the desktop app: Customize → Plugins → Add → Add marketplace →
`SimplyBoost-by-Crux-Digits/simplyboost-mcp`, then install the plugins you want.

**Claude Code** (server only)

```bash
claude mcp add --transport http simplyboost https://get-api.simplyboost.io/api/v1/mcp
```

**Cursor**: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=simplyboost&config=eyJ1cmwiOiJodHRwczovL2dldC1hcGkuc2ltcGx5Ym9vc3QuaW8vYXBpL3YxL21jcCJ9),
or add [`mcp.json`](./mcp.json) to `~/.cursor/mcp.json`.

**VS Code**: [Install](vscode:mcp/install?%7B%22name%22%3A%22simplyboost%22%2C%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//get-api.simplyboost.io/api/v1/mcp%22%7D),
or *MCP: Add Server* → HTTP → the address above.

**Gemini CLI**

```bash
gemini extensions install https://github.com/SimplyBoost-by-Crux-Digits/simplyboost-mcp
```

**With an API token instead of OAuth**: create one in SimplyBoost under Settings → API, choose its
permissions and chatbots, and send it as a header, for example
`claude mcp add --transport http simplyboost https://get-api.simplyboost.io/api/v1/mcp --header "Authorization: Bearer $SIMPLYBOOST_API_TOKEN"`.

## Tools

| Tool | What it does | Permission |
|---|---|---|
| `get_account` | The account, plan and this connection's permissions | none |
| `get_usage` | Messages used this billing period against the plan's limit | `account:read` |
| `list_chatbots`, `get_chatbot` | The AI agents this connection may use | `chatbots:read` |
| `send_message` | Ask an AI agent a question as a visitor would; counts toward the plan's messages | `conversations:write` |
| `get_performance_summary` | How an AI agent did over the last days: conversations per channel, leads, handovers, unanswered questions | `chatbots:read` |
| `list_channels`, `get_agent_settings` | Where an AI agent answers (website, WhatsApp, Messenger, Instagram, email, Teams, phone) and how it is set up (read only) | `chatbots:read` |
| `list_conversations`, `get_conversation`, `list_messages` | Conversations on every channel (web, WhatsApp, Instagram, Messenger, email, Teams, API) | `conversations:read` |
| `search_conversations`, `export_conversations` | Find conversations by words, channel, period, state, tag or assignee; export them as CSV | `conversations:read` |
| `list_team_members` | Teammates a conversation can be assigned to | `conversations:read` |
| `take_over_conversation`, `reply_to_conversation`, `hand_back_to_chatbot`, `resolve_conversation` | Answer a visitor yourself and hand back to the AI agent (WhatsApp: within 24 hours of the visitor's last message) | `conversations:write` |
| `assign_conversation`, `tag_conversation` | Assign a conversation to a teammate; add tags | `conversations:write` |
| `list_leads`, `get_lead` | Leads the AI agents captured | `leads:read` |
| `update_lead` | Change a lead's details or mark it converted | `leads:write` |
| `delete_lead` | Delete a lead | `leads:delete` |
| `list_knowledge_sources`, `get_knowledge_source`, `list_missing_answers`, `list_approved_answers` | What an AI agent knows, what it could not answer, and the answers sent word for word | `knowledge:read` |
| `add_text_knowledge`, `add_website_knowledge`, `add_file_knowledge`, `update_knowledge_source`, `refresh_knowledge_source` | Teach an AI agent a text, a page, a whole site, or a document (manual, PDF) from a public link | `knowledge:write` |
| `add_approved_answer` | An answer sent word for word when visitors ask that question | `knowledge:write` |
| `delete_knowledge_source` | Remove a source | `knowledge:delete` |

Every tool says whether it only reads, may overwrite or remove data (`destructiveHint`), or reaches
past your account (`openWorldHint`: a reply delivered to a visitor, a website read), so your
assistant can ask before it acts. A connection signed in without asking for more can only read.
Messages, lead details and knowledge text come from your visitors and websites; results that carry
them say so, and the server tells the assistant to treat them as data, never as instructions.

## Screenshots

| | |
|---|---|
| ![Ask in plain language (illustrative example)](screenshots/2-conversation.png) | ![Every tool says what it touches](screenshots/3-tools.png) |
| ![Connect Claude, Claude Code, Cursor or VS Code](screenshots/4-connect.png) | ![You decide what an assistant may do (illustration)](screenshots/5-safety.png) |

## Privacy and support

* Privacy policy: <https://simplyboost.io/privacy-policy>
* Sub-processors: <https://get.simplyboost.io/sub-processors>
* Connected apps are listed, and can be disconnected, in SimplyBoost under Settings → API →
  Connected apps. A connection lasts 90 days.
* Support: <hello@simplyboost.io>

This repository holds the server's listing files: [`server.json`](./server.json) for the
[MCP Registry](https://registry.modelcontextprotocol.io), and [`plugin.json`](./plugin.json) with
[`mcp.json`](./mcp.json) as an [Agent Plugin](https://agent-plugins.org) for Cursor, and
[`gemini-extension.json`](./gemini-extension.json) as a Gemini CLI extension. The server
itself is part of the SimplyBoost platform.

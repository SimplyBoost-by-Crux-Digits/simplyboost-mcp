---
name: multi-agent
description: Compares several SimplyBoost AI agents on one account - per brand, country, language or audience (customers, dealers, installers) - on volume, handovers, leads, unanswered questions and setup, and says which needs attention. Use when the user says "compare my agents", "which of my chatbots performs best", "how are the Dutch and German agents doing", "dealer agent versus customer agent", "overview of all my SimplyBoost agents".
---

# Compare agents

A read-only comparison of every agent on the account. Every number comes from a tool result in this run. Runs on the SimplyBoost MCP server.

## Round 1

`list_chatbots` (page through all). If there are more than eight, ask which to include.

## Round 2 (together, for each agent)

- `get_performance_summary` with `days` = 7 unless the user names a period.
- `list_channels`.
- `get_agent_settings`: language and role, to label the agent.

## Table

| Agent | Role / language | Channels | Conversations | Change | Handed to team | Leads | Open missing answers |
|---|---|---|---|---|---|---|---|

Handover rate = handed to team ÷ conversations. Under 20 conversations, give counts without rates and say the sample is small.

## Findings

Three to five lines: which agent needs attention and why (a channel needing reconnection, a rising handover rate, many open missing answers), and where one agent's setup could help another (an approved answer or knowledge source to copy). Offer agent-checkup on the agent that needs it most.

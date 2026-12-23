---
name: overview
description: "Use when the user asks what Tellagen is or what it can do for them, or how to connect, install, set up or sign in to Tellagen (MCP server) in Claude Code, Codex, Cursor or another AI client."
---

# Tellagen: what it is for, and how to connect

[Tellagen](https://tellagen.com) is a Slack-first incident workspace: declaration and coordination, timelines, diagnosis with evidence, customer impact, response actions and postmortems. The Tellagen MCP server lets an AI client on your own computer work on the incidents of your workspace. Your client keeps its own access to Grafana, GitHub, Kubernetes and other tools. Tellagen never stores those credentials.

## What you can ask for

- **Diagnose an incident.** "Diagnose the waiting Tellagen run" or "Investigate incident #42". The client reads the incident, tests causes with your tools, posts findings with evidence and completes the run. A person accepts or rejects the root cause in Tellagen.
- **Ask about incidents.** "What is active?", "Show the timeline of incident 42", "Search past incidents for checkout timeouts".
- **Help during the response.** Add timeline entries and action items, list affected customers, keep the situation report current. A severity, a status, a role or a stakeholder update is a proposal that a person accepts.
- **Answer postmortem requests.** Turn a revision request into proposed changes, or suggest runbooks from a published postmortem.

## Connect

You need a Tellagen workspace and a responder seat, and Node.js 18 or later.

- **Claude Code:** `/plugin marketplace add tellagen/tellagen-marketplace`, then `/plugin install tellagen@tellagen-marketplace`, then `/tellagen:connect`.
- **Codex:** `codex mcp add tellagen -- npx -y @tellagen/mcp-server@latest`
- **Other clients that start local MCP servers** (Cursor, VS Code, Claude Desktop and others): add a server with the command `npx` and the arguments `-y @tellagen/mcp-server@latest`.

Then sign in: `/tellagen:connect` in Claude Code with the plugin, `npx @tellagen/mcp-server login` in a terminal, or ask the client to sign in to Tellagen. The browser shows a short code. Check that it matches, then approve. There is no key to copy.

For a machine with no browser sign-in, create an API key in **Settings > API Keys** with the **Local Diagnosis** preset and set `TELLAGEN_API_KEY` and `TELLAGEN_API_URL` for the server. Never paste a key into a chat.

Details of each client and each tool: the [server README](https://github.com/Tellagen/tellagen-mcp-server#readme).

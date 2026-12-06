# AGENTS.md

Instructions for AI coding agents that work with this repository or that connect to ThriveDesk.

## What this repository is

This repository holds the public configuration for the ThriveDesk MCP server. The server itself is hosted at `https://mcp.thrivedesk.com`. There is no server code here, and there is nothing to build, install or run.

| Path | What it is |
| --- | --- |
| `plugin.json` | Agent Plugin manifest (https://agent-plugins.org). It is a closed schema: do not add top-level fields. Put client-specific data under `extensions`. |
| `mcp.json` | MCP server config for Agent Plugin clients. |
| `gemini-extension.json` | Gemini CLI extension manifest. |
| `skills/<name>/SKILL.md` | Agent skills for common ThriveDesk tasks. |
| `llms-install.md` | Install steps for agents that set up the server for a person. |
| `assets/` | Logos. |

## Connect to ThriveDesk

1. Add a remote MCP server named `thrivedesk` with the URL `https://mcp.thrivedesk.com` and the Streamable HTTP transport. Do not add a path or an API key.
2. Start the connection. The person signs in to ThriveDesk in the browser, picks one workspace and an access preset (Read-only, Standard or Full), and approves. OAuth details: https://www.thrivedesk.com/auth.md
3. Test with a harmless request: "List my ThriveDesk inboxes." Real inbox names mean it works.

The person needs a ThriveDesk Standard or Unlimited plan.

## Rules for agents

- Never ask the person for their ThriveDesk password or an API key for the MCP server.
- Grant and use the least access the task needs.
- Draft first. Send a reply to a customer only when the person agrees. Replies, live chat replies and forwards reach the customer at once; notes and drafts do not.
- Every action shows in the conversation under the person's name.

## Skills

| Skill | Use it to |
| --- | --- |
| `connect-thrivedesk-mcp` | Connect an assistant to a workspace and fix connection errors. |
| `triage-thrivedesk-conversations` | Find, read, tag, assign and move conversations. |
| `reply-to-thrivedesk-customers` | Draft, schedule or send replies safely. |
| `report-on-thrivedesk-helpdesk` | Pull conversation and agent reports for a date range. |

Install them with `npx skills add thrivedesk/thrivedesk-mcp`.

## Editing this repository

- The skills are copies. Their source is the ThriveDesk website, which serves them at https://www.thrivedesk.com/.well-known/agent-skills/index.json. Change both copies together.
- Keep `plugin.json`, `gemini-extension.json` and `README.md` in step when the description or version changes.
- Each `SKILL.md` needs `name` and `description` frontmatter, and `name` must match its folder.

## More information

- Product page: https://www.thrivedesk.com/mcp/
- Setup guide and full action list: https://help.thrivedesk.com/en/mcp
- Docs MCP server (public, read-only): https://www.thrivedesk.com/docs/mcp
- Site guide for agents: https://www.thrivedesk.com/llms.txt
- REST API: https://developer.thrivedesk.com

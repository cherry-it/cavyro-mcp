# Changelog

Versions match the `com.cavyro/cavyro` entry in the [MCP Registry](https://registry.modelcontextprotocol.io). The hosted server at `https://ai.cavyro.com/mcp` is updated continuously; a new version here means the registry listing changed.

## 1.3.0 (2026-12-03)

- Email in the unified inbox: read and answer email threads next to the chat channels, and start a new email. Like every outgoing message, it is sent only after the user approves it.
- Scheduled messages: queue a chat message to go out later, then list, change or cancel what is queued. Follow-up reminders can be listed across all chats ("which follow-ups am I late on?").
- Bulk work: tag or untag many deals, contacts or companies in one call, and assign contacts and companies to teammates in bulk. Contacts and companies now have assignees, like deals.
- Tags: every new tag gets a color on its own. Renaming, recoloring and deleting a tag is for workspace admins, and a tag that an automation or an unsent campaign still uses cannot be deleted; the error names what uses it.
- Duplicates: list the contact and company pairs Cavyro thinks are the same record, and dismiss the false ones.
- Mentions: mark an @mention as handled without replying.
- Coverage grew from 225 to 238 operations across 24 resources. Still nine tools.

## 1.2.0 (2026-11-13)

- Unified inbox: WhatsApp, Instagram, LinkedIn, Messenger and Telegram conversations in one `inbox_chat` resource. Read a thread, draft or send a reply (sent only after the user approves it), set follow-up reminders, and compare reply speed and message volume across channels.
- Features a workspace has turned off are hidden from the tool surface.
- Listing description: an agentic CRM for teams that sell in chat, no longer Telegram-only.

## 1.1.0 (2026-10-31)

- Project management: projects, folders, task lists, tasks and subtasks, with bulk moves and the project tree in one call.
- Project reports (workload, tasks at risk, throughput, project health, cycle time).
- My Work: what's due, open mentions, Telegram follow-up reminders and assigned deals.
- Coverage grew from about 140 to over 200 operations across 24 resources. Still nine tools.
- Listing description now names projects and tasks.

## 1.0.1 (2026-09-11)

- Listing links this repository (`repository` in `server.json`), as required by the GitHub MCP Registry.

## 1.0.0 (2026-08-30)

- First listing in the MCP Registry as `com.cavyro/cavyro`, verified by DNS on `cavyro.com`.
- Remote: Streamable HTTP at `https://ai.cavyro.com/mcp`, bearer token plus `X-Workspace-Id` header.
- Nine generic tools over a resource and action registry, covering around 90 CRM operations.

# Uptacular MCP tool cheat sheet

Endpoint: `https://www.uptacular.cloud/v1/mcp` (Streamable HTTP). Auth: OAuth 2.1 browser sign-in, or an API key (`Authorization: Bearer upt_…`) for headless agents.

Call `uptacular_context` first. Every other tool takes `workspace_id`. There is no help tool: read `tools/list` for live schemas. A read-only key or app only gets the tools that read.

## Session

| Tool | Use |
| --- | --- |
| `uptacular_context` | Who you are acting as, and the workspaces you can use. |

## Pages, domains, and layout

| Tool | Use |
| --- | --- |
| `list_pages` / `get_page` | Workspace pages; one page with groups, components, monitors, and current state. Heartbeat `token` is `null` for read-only access. |
| `create_page` / `update_page` / `delete_page` | Make, rename, or delete a page. Delete can't be undone. |
| `reorder_page` | Set group and component order. Name every one. |
| `get_domain` / `set_domain` / `remove_domain` | Custom domain setup and the DNS records it needs. |
| `create_group` / `update_group` / `delete_group` | Groups. Deleting a group leaves its components on the page. |
| `create_component` / `update_component` / `delete_component` | Components. Updates send every field. Delete removes the component's monitors. |

## Monitors and checks

| Tool | Use |
| --- | --- |
| `create_monitor` / `update_monitor` / `delete_monitor` | Web or heartbeat monitors. `kind` can't change later. A new `url` deletes history. Updates send every field. |
| `list_checks` | Latest results from each region. |
| `get_response_times` | How long checks took over 1, 7, 30, or 90 days (`days`, default 1). |

## Incidents

| Tool | Use |
| --- | --- |
| `list_incidents` / `get_incident` | Open and recent incidents, drafts waiting to publish, and what monitors found. |
| `open_incident` | Tell visitors about an incident. Public at once. |
| `comment_on_incident` | Post an update. `state: resolved` ends it. Repeat with the same `operation` UUID to post once. |
| `publish_draft` / `dismiss_draft` | Publish or drop what checks drafted. `draft_id` is the ID of a comment with `draft` set. |

## Alerts and team

| Tool | Use |
| --- | --- |
| `list_alert_destinations` | Where alerts go, and whether each is confirmed. |
| `create_alert_destination` | Email, Slack, or webhook. Webhook signing secret is shown once. |
| `delete_alert_destination` / `test_alert_destination` | Stop a destination, or send a test alert. |
| `get_team` | Workspace members and invitations. |

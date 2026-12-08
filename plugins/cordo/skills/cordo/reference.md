# Cordo MCP tool cheat sheet

Endpoint: `https://api.cordo.cloud/mcp` (Streamable HTTP). Auth: OAuth 2.1 browser sign-in (or personal access token `Authorization: Bearer lxp_…`).

Call `cordo_help` for the live catalogue and investigation recipes. This file is a compact map, not a schema dump.

## Session

| Tool | Use |
| --- | --- |
| `cordo_context` | Session primer: user, non-empty streams with key field hints, views; full-access callers also get `workspaces`. |
| `cordo_help` | Catalogue + recipes. Optional `name` for one tool. |
| `describe_stream` | Metadata, learned field catalog, roles, schema status, `analytics_sync` (materialization lag / dead events). |
| `list_shapes` | Insights: event shapes (key sets) ranked by frequency, with share and first/last seen. |

## Investigate

| Tool | Use |
| --- | --- |
| `query` | Aggregates / search (`count`, `sum`, `avg`, `max`, percentiles, `events`). |
| `top_values` | Top values for one field (group-by count). |
| `sample_events` | Matching event samples. |
| `recent_events` | Raw Postgres ingest tail. |
| `summarize_stream` | Volume + top values + samples in one call. |
| `ops_digest` | Ops triage: volume, status/level mix, app errors vs scanner 404s, error/warn message breakdown, slow routes, failing jobs, open findings. |
| `get_trace` | Request timeline by `request_id`. |
| `event_context` | Surrounding events for one `event_id`. |

## Patterns and findings

| Tool | Use |
| --- | --- |
| `list_patterns` | Mined log patterns for a window. |
| `list_findings` | Anomaly findings (`open` default). Lean rows; `verbose=true` adds reasons and `investigation_path`. |
| `get_finding` | One finding with reasons, evidence, next steps. |
| `manage_findings` | `dismiss` / `reopen` / `mute` / `unmute` / `list_mutes`. |

## Views and resources

| Tool | Use |
| --- | --- |
| `manage_views` / `resolve_view` / `tail_view` | Saved views. |
| `manage_streams` | Stream list/get/create/update/delete. `get` shows `anomaly_detection`; create/update accept it (`enabled`, `frequency` `15m`/`1h`/`6h`/`24h`, `sensitivity` `low`/`medium`/`high`, `min_events`, `excluded_services`; needs the Settings stream role). |
| `manage_stream_api_keys` | Ingest key lifecycle (`reveal_secret: true` on create/rotate). |
| `ingest_events` | Sample JSON events (not production shipping). |
| `manage_metrics` | Recorded metric CRUD + series. |
| `manage_monitors` | Detection monitor CRUD + `history`. |
| `manage_channels` | Notification channel CRUD / test-fire. |
| `manage_alerts` | List/get alerts and evidence. |

## Access (full-access token or OAuth session only)

| Tool | Use |
| --- | --- |
| `manage_stream_members` | Stream members and invitations: `list` / `invite` / `update` / `remove` / `cancel_invitation`. |
| `manage_workspace` | `list` / `get` / `create` / `update` (name, time zone). |
| `manage_workspace_members` | Workspace members and invitations: `list` / `invite` / `update_role` / `remove` / `cancel_invitation`. |
| `manage_api_tokens` | `list` / `revoke` your PATs (never secrets). Create and rotate in Settings > API tokens. `confirm_self: true` to revoke the token in use. |
| `manage_connected_apps` | `list` / `revoke` OAuth-connected apps. `confirm_self: true` to revoke this session's grant. |

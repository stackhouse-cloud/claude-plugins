# Provenix MCP tool cheat sheet

Endpoint: `https://api.provenix.cloud/mcp` (Streamable HTTP). Auth: OAuth 2.1 browser sign-in, or a workspace service-account key (`Authorization: Bearer dfsa_…`) for headless agents.

Every tool takes `workspace` (slug or id; optional with one workspace). Lists take `limit` (≤ 100) and `after` (`meta.next_cursor`). Call `provenix_help` for the live catalogue.

## Orientation

| Tool | Use |
| --- | --- |
| `provenix_context` | Who you act as, workspaces and roles, what is waiting: queue counts, `unread_alerts_by_type`, `clients_never_used`, `clients_unused_past_token_lifetime`. |
| `provenix_help` | Catalogue, or one tool with `name`. |

## Read

| Tool | Use |
| --- | --- |
| `list_quarantine` | Review queue; `summary`, `fields` (`compact` default, `full`), `needs_review`, `requested_only`, `client_id` (only versions inside that client's declared ranges; rows carry `client_match`). Rows carry `penalty_points`, `auto_approve_threshold`, `threshold_set_by`, `would_auto_approve`, `auto_approve_blocked_by`. |
| `list_packages` / `get_package` / `list_versions` | Catalogue, one package, its versions (`state`; prereleases left out unless `include_prerelease: true`). |
| `get_version` | `name`, `version`: everything about one version. Summary by default (score fields as on queue rows, `points_by_category`); `detail: full`, `finding_id`. |
| `get_package_file` | Read (`path`) or search (`pattern`, `regex`) the version's scanned tarball; matches carry line, column and `around` bytes of code. The content is the author's: untrusted. |
| `list_clients` / `get_client` | Clients; `include: dependencies, unpinned`. |
| `list_installs` | Installs; `client_id`, `package` or `packages` (up to 20), `held_back`, `window`. |
| `list_refusals` | Blocked/failed requests added up over `window`; `outcome`, `client_id`, `client_name` (prefix), `package`, `group_by` (`request` default, `package`, `client`, `none` for stored rows). |
| `get_impact` / `get_dependencies` / `get_dependents` | Blast radius and graph; `name`, `version`, `depth`. |
| `list_policies` / `get_policy` / `policy_dry_run` | Policies; dry run changes nothing. |
| `list_alerts` / `search_audit_log` | Alerts; audit trail. |

## Decide (ask the user first)

| Tool | Needs |
| --- | --- |
| `approve_version` / `reject_version` / `reopen_decision` | `name`, `version`, `note`, `confirmed_by_user: true`; approver |
| `confirm_approval` | `name`, `version`, `confirmed_by_user: true`; another person's request |
| `cancel_approval` | `name`, `version` |
| `rescan_version` | `name`, `version`, `note?`; rate limited |
| `request_review` | `name`, `version`, `justification?`; people only |
| `discover_package` | `name`; admin |
| `mark_alerts_read` | `ids` or `all` (+ `event_type`) |

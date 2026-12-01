# MCP tool → REST endpoint map

Every tool the Sillage MCP registers (names below drop the `sillage_v2_` prefix), with its REST
equivalent. Paths are relative to `https://api.getsillage.com/api/v3`; the MCP calls these same
routes under the hood. A tool not in this table doesn't exist — older skill versions named agent,
watchlist and target-account tools that are gone.

## Setup / meta

| MCP tool              | REST                                                                           |
| --------------------- | ------------------------------------------------------------------------------ |
| `get_setup_state`     | `GET /setup-state` — same checklist; the tool adds `recommended_next_tool`.    |
| `get_requests_status` | `GET /requests-status` — everything still being prepared.                      |
| `get_onboarding_step` | **No endpoint.** Guided setup, one step per call; over REST follow `GET /setup-state`. |
| `get_capabilities`    | **No endpoint.** Routing guide text.                                           |
| `get_signal_performance` | `GET /signal-performance` (`days`)                                          |
| `get_credits`         | `GET /credits/balance` + `GET /usage` (cursor)                                 |
| `get_signal_playbook` | **No endpoint.** Reference text (also the MCP resource `sillage://playbooks`). |
| `list_types`          | **No endpoint.** Fixed type → kind pairs (see glossary "List").                |

Rate limits have no tool: read the `X-RateLimit-*` headers on any response.

## Business units (personas)

| MCP tool         | REST                                                         |
| ---------------- | ------------------------------------------------------------ |
| `get_personas`   | `GET /personas` (+ `GET /personas/{persona_id}`)             |
| `create_persona` | `POST /personas` — adds a business unit                      |
| `update_persona` | `PATCH /personas/{persona_id}` — only the fields sent change |

## Lists

| MCP tool             | REST                                                                            |
| -------------------- | ------------------------------------------------------------------------------- |
| `create_list`        | `POST /lists`                                                                   |
| `list_lists`         | `GET /lists`                                                                    |
| `get_list`           | `GET /lists/{kind}/{list_id}`                                                   |
| `update_list`        | `PATCH /lists/{kind}/{list_id}` (incl. `signal_buckets` = monitor the whole list) |
| `delete_list`        | `DELETE /lists/{kind}/{list_id}`                                                |
| `list_members`       | `GET /lists/{kind}/{list_id}/members`                                           |
| `add_list_members`   | `POST /lists/{kind}/{list_id}/members` `{members}`                              |
| `remove_list_member` | `DELETE /lists/{kind}/{list_id}/members/{member_id}`                            |
| `restore_list`       | `POST /lists/{kind}/{list_id}/restore`                                          |
| `list_membership_logs` | `GET /lists/{kind}/{list_id}/membership-logs`                                 |

## Account monitoring

| MCP tool                 | REST                                                                |
| ------------------------ | ------------------------------------------------------------------- |
| `get_account_monitoring` | `GET /account-monitoring` — totals and monthly cost                 |
| `set_account_monitoring` | `PUT /account-monitoring/accounts` — monitor / stop accounts (paid) |

## Signal catalogue & setups

| MCP tool                 | REST                                                                                    |
| ------------------------ | --------------------------------------------------------------------------------------- |
| `get_signal_templates`   | `GET /signal-templates` / `GET /signal-templates/{id}`                                  |
| `get_signal_setups`      | `GET /signal-setups` (`?persona_id=`) / `GET /signal-setups/{id}`                       |
| `create_signal_setup`    | `POST /signal-setups` `{signal_template_id, parameters, persona_id?, is_auto_run?, name?}` |
| `configure_signal_setup` | `PATCH /signal-setups/{id}` (merge; `null` removes a key)                               |
| `delete_signal_setup`    | `DELETE /signal-setups/{id}`                                                            |

## Runs & signals

| MCP tool            | REST                                                                                 |
| ------------------- | ------------------------------------------------------------------------------------ |
| `launch_signal_run` | `POST /signal-runs` `{signal_setup_id}` → `202`, one run per direction (+ Discovery) |
| `get_signal_run`    | `GET /signal-runs/{id}` (+ `GET /signal-runs` to list)                               |
| `list_signals`      | `POST /signals/query` (cursor)                                                       |
| `count_signals`     | `POST /signals/count`                                                                |
| `get_signal`        | `GET /signals/{id}`                                                                  |
| `delete_signal`     | `DELETE /signals/{id}`                                                               |

## Accounts, people & content

| MCP tool                | REST                                                          |
| ----------------------- | ------------------------------------------------------------- |
| `list_company_mappings` | `GET /company-mappings`                                       |
| `get_company_mapping`   | `GET /company-mappings/{mapping_id}`                          |
| `get_company`           | `GET /companies/{id}`                                         |
| `search_companies`      | `POST /companies/query`                                       |
| `set_company_linkedin_page` | `PATCH /companies/{id}` `{linkedin_url}`                  |
| `get_lead`              | `GET /leads/{id}`                                             |
| `search_leads`          | `POST /leads/query` (cursor) + `POST /leads/count`            |
| `update_lead`           | `PATCH /leads/{id}`                                           |
| `enrich_lead`           | `POST /leads/{id}/enrich` → `202` (paid)                      |

## Things REST adds beyond the MCP

- **Contents**: `POST /contents/query` (cursor), `GET /contents/{id}`.
- **Content requests**: `POST /content-requests/query` (cursor), `GET /content-requests/{id}`.

Gone from v3 (no route, no tool): agents, watchlists, the target account list, `enrich-company-mapping`,
signal buckets, the singular `/persona` and signal create/update. Key accounts are customer/prospect list members;
mapping follows monitoring.

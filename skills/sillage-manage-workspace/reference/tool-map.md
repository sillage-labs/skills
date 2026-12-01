# Tool map — the MCP v2 tools, grouped

Every `sillage_v2_*` tool you use to set up or edit a workspace, with its key params and its write
class. **Write class is the thing to get right:**

- **READ** — safe, no change.
- **CREATE** — makes a new object.
- **PATCH** — changes only what you send; everything else is kept.
- **APPEND** — adds to a collection; existing items are kept.
- **DESTRUCTIVE** — removes; not reversible.
- **TRIGGER** — enqueues async work; poll a status tool afterwards.
- **BILLED** — spends credits; state the cost and get a yes first.

Every tool refuses an argument it does not declare (422 naming it) — never pad calls with guessed keys.

## Contents

- [Setup / status](#setup--status)
- [Personas (business units)](#personas-business-units)
- [Lists](#lists)
- [Account monitoring](#account-monitoring)
- [Signal catalogue & setups](#signal-catalogue--setups)
- [Runs & detections](#runs--detections)
- [Accounts, people & content](#accounts-people--content)
- [Prompts & resources](#prompts--resources)

## Setup / status

| Tool                  | Class | Key params | Notes                                                                                                                                                                                                                                                                                                                             |
| --------------------- | ----- | ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `get_setup_state`     | READ  | —          | `checklist.{persona, accounts, signal_setups, contents}`, each with `status` (ok/warning/blocked), `message`, and `recommended_next_tool` when there is a next step. `signal_setups.missing_priority_types` = which of `job-change`, `engaged-with-competitors-on-linkedin`, `mentioned-keywords-on-linkedin` aren't set up yet; other templates: `get_signal_templates(tags: ["not_set_up"])`. `persona` reports `job_titles_set` / `locations_set`. |
| `get_requests_status` | READ  | `page?`    | Everything in flight: `data[]` typed `account_mapping`, `key_account_content`… or `signal`, each `pending` / `in_progress` with a plain-language `label`. Empty = nothing running.                                                                                                                                                |
| `get_onboarding_step` | READ  | `answered_step?`, `intent?` | The guided setup: the next step, its one question, what to save on a yes. Call again after each answer; answers `already_set_up` when nothing is left. |
| `get_capabilities`    | READ  | —          | Which tool answers which need, and what Sillage does not do.                                                                                                                                                                                                                                                                     |
| `get_credits`         | READ  | `created_at_from/to?`, `cursor?`, `limit?` | No argument: the balance and its batches. With any argument: the usage history (cursor pagination). Works before the free trial. |
| `get_signal_performance` | READ | `days?` | Per setup: people found, qualified, rejected by reason; `alerts` name the `lever` to change (setup or persona). For "why so few leads". |

## Personas (business units)

| Tool             | Class  | Key params                                                                                                                                                       | Notes                                                                                                                          |
| ---------------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| `get_personas`   | READ   | `page?`, `page_size?`                                                                                                                                            | Every active persona with its `id` and targeting. Empty list = no persona yet.                                                 |
| `create_persona` | CREATE | `job_titles[]`, `locations[]` (both required), `name?`, `excluded_job_titles[]`, `headcounts[]`, `industries[]`, `seniorities[]`, `exclusion_criteria[]`, `tag?` | Always adds a persona. A workspace without business units refuses a second one (403, "contact Sillage"). Returns its `id`.     |
| `update_persona` | PATCH  | `persona_id` + any field above                                                                                                                                   | Only sent fields change; a list you send replaces that list whole. `job_titles` / `locations`, when sent, still need ≥1 entry. |

Allowed values: `seniorities` = `owner`, `founder`, `c_suite`, `partner`, `vp`, `head`, `director`,
`manager`, `senior`, `entry`, `intern`; `headcounts` = `"1-10"`, `"11-50"`, `"51-200"`, `"201-500"`,
`"501-1,000"`, `"1,001-5,000"`, `"5,001-10,000"`, `"10,001+"` (keep the commas); `locations` = countries
(name or ISO code), continents and regions, or `"Worldwide"` alone — a city or a misspelling is refused
(422 `invalid_location`).

## Lists

| Tool                 | Class       | Key params                                                                                 | Notes                                                                                                                                                                                                             |
| -------------------- | ----------- | ------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `list_types`         | READ        | —                                                                                          | `type` → `kind`: `competitor`/`partner`/`customer`/`prospect` → company; `influencer`/`champion`/`employee` → profile.                                                                                            |
| `create_list`        | CREATE      | `type`, `name`, `description?`, `persona_ids?`, `signal_buckets?`, `tier?`                 | `type` immutable. `employee` refused (the "All my employees" list is built in). `signal_buckets` only on customer/prospect lists (`["essential"]` is **BILLED**); `tier` (1–3, default 1, set once) only on prospect lists. Created empty. |
| `list_lists`         | READ        | `type?`, `persona_id?`, `include_archived?`, `page?`                                       | Each list: `type`, `kind`, `member_count`, `monitoring_by_persona[]` (`monitored_count`, `not_covered_count`; customer/prospect only), `signal_buckets`, `mode`, `archived`, `persona_ids`. |
| `get_list`           | READ        | `kind`, `list_id`                                                                          | Includes `is_deletable` / `not_deletable_reason`. A smart list (`mode`) is managed in the app only.                                                                                                               |
| `update_list`        | PATCH       | `kind`, `list_id`, `name?`, `description?`, `signal_buckets?`, `archived?`, `persona_ids?` | `signal_buckets: ["essential"]` monitors every account, now and later (**BILLED**); `null` stops. `persona_ids` replaces the attachment; `[]` = every persona; refused (409, `signal_setup_ids`) while a setup of a dropped persona uses the list. Archiving follows the delete rules. |
| `delete_list`        | DESTRUCTIVE | `kind`, `list_id`                                                                          | Refused (409) while a signal setup reads it, when it's the only list of its type and tier for its persona (or the only one attached to no persona), or for "All my employees". Undo with `restore_list`.          |
| `restore_list`       | CREATE      | `kind`, `list_id`                                                                          | Brings a deleted list back with its members and settings. A monitored list is monitored, and **BILLED**, again right away.                                                                                     |
| `list_members`       | READ        | `kind`, `list_id`, `q?`, `signal_buckets?`, `monitoring_status?`, `persona_id?`, `page?`   | Member `id` = workspace company id (company lists) or lead id (people lists). Customer/prospect members carry `monitoring[]` per persona (`monitored`, `not_covered`, `monitored_elsewhere`, `not_monitored`).    |
| `add_list_members`   | APPEND      | `kind`, `list_id`, `members:[{linkedin_url}\|{linkedin_handle}\|{domain}, company?]`       | ≤100 per call, idempotent. `domain` on company lists only. `company` on champion lists only. Partial success in `data`: `added`, `already_in_list`, `rejected[].code` (`multiple_domain_matches`, `domain_not_resolved`, …) — a 200 can add nothing. Before the free trial: ≤10 key accounts, ≤100 companies per competitor/partner type, ≤20 companies per call. |
| `remove_list_member` | DESTRUCTIVE | `kind`, `list_id`, `member_id`                                                             | `member_id` from `list_members`. This is how a key account is removed.                                                                                                                                            |
| `list_membership_logs` | READ      | `kind`, `list_id`, `page?`                                                                 | Who joined or left the list, or had its monitoring changed, with the `reason`.                                                                                                                                    |

## Account monitoring

| Tool                     | Class         | Key params                                                                            | Notes                                                                                                                                                                                    |
| ------------------------ | ------------- | ------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `get_account_monitoring` | READ          | `persona_id?`                                                                         | `is_billed` (`false` = free, no cost to state), `monitored_count`, `not_covered_count`, `price_per_account_credits`, `monthly_cost_credits`, `renewal_shortfall_credits`, `by_persona[]`. An account is paid once per persona.           |
| `set_account_monitoring` | PATCH, BILLED | `company_ids[]` (≤1,000), `monitored` (`true` \| `false`), `persona_id?`             | Charged in the same call unless a paid month is already running; stopping doesn't refund the month. Starts with the free trial. Accounts not on a list of that persona, or with no confirmed LinkedIn page (`not_identified`, `to_confirm`), come back in `rejected` (still a 200). Whole list → `update_list`. |

## Signal catalogue & setups

| Tool                     | Class       | Key params                                                                                      | Notes                                                                                                                                                                                                                                                                                      |
| ------------------------ | ----------- | ----------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `get_signal_templates`   | READ        | `signal_template_id?`, `persona_id?`, `categories?`, `subjects?`, `scopes?`, `tags?`, `name?`   | The catalogue. Only `status: live` can be set up. Each template: stable `key`, environment-specific `id`, `scopes`, `pricing`, `tags` (`popular`, `not_set_up`), and `fields` (`key`, `required`, `options`, `default`, `hint`, `control`, `list_type`, `only_with_discovery`, `applied`). |
| `create_signal_setup`    | CREATE      | `signal_template_id`, `parameters` (required, may be `{}`), `persona_id?`, `name?`, `is_auto_run?` | `parameters.scopes` is required on every template. List templates need `parameters.list_id`. `persona_id` required with several personas (except champion and the two job-offer templates, unless `use_persona_job_titles` is on). Persona without a job title + location → 422. `parameters.max_signals_per_week` (≥1, `discovery` only) caps the weekly signals. `is_auto_run: true` runs once right away, then at the template's `cadence`. Before the free trial: ≤5 setups. |
| `get_signal_setups`      | READ        | `signal_setup_id?`, `persona_id?`, `page?`, `response_format?`                                  | Each setup: `signal_template`, `persona_id`, `parameters` as applied (defaults filled), `is_auto_run`, `status` (`enabled`/`disabled`), `last_detected_at`, `billed_signals_this_week`, `is_weekly_max_reached`. Some older signals aren't listed but still count in `get_setup_state`.          |
| `configure_signal_setup` | PATCH       | `signal_setup_id` + one of `name`, `status`, `parameters`, `is_auto_run`, `persona_id`           | `parameters` merged into saved ones; `null` removes a key. `status: "disabled"` pauses, `"enabled"` resumes. `parameters.list_id` can change (a list of the right type, on the setup's persona or none). `persona_id` only on a setup with no persona, once; otherwise the persona can't change. |
| `delete_signal_setup`    | DESTRUCTIVE | `signal_setup_id`                                                                               | Stops it, frees its list. Confirm the setup by name with the user first.                                                                                                                                                                                                                   |

## Runs & detections

| Tool                  | Class       | Key params                                                                                                                                           | Notes                                                                                                                                                                                                             |
| --------------------- | ----------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `launch_signal_run`   | TRIGGER     | `signal_setup_id`, `lookback_days?`                                                                                                                  | Returns `data[]`, one run per direction, each with an `id`. `lookback_days` (default 90; 1–90 keyword and job-offer, 1–180 competitor, partner and influencer) only on their account-monitoring runs; refused elsewhere. 402 = can't pay or no free trial yet. |
| `get_signal_run`      | READ        | `signal_run_id` (the run `id`)                                                                                                                       | `status`: `pending` → `in_progress` → `completed` \| `failed`. Skipped accounts in `metadata.failed.dropped_company_ids`.                                                                                         |
| `list_signals`        | READ        | `limit?`, `cursor?`, `signal_setup_id?`, `signal_run_id?`, `signal_types?`, `lead_id?`, company filters, `countries?`, `cities?`, `signal_date_from/to`, `detected_at_from/to` | The detection feed, newest first. Cursor pagination: pass `meta.cursor.next` back as `cursor` while `meta.cursor.has_more`.                                                                                       |
| `count_signals`       | READ        | the `list_signals` filters (no `cursor`, `limit`)                                                                                                    | How many detections match — to size a result before reading it.                                                                                                                                                  |
| `get_signal`          | READ        | `signal_id`                                                                                                                                          | One detection, payload in `details`.                                                                                                                                                                              |
| `delete_signal`       | DESTRUCTIVE | `signal_id`                                                                                                                                          | Removes one detection. Rarely needed.                                                                                                                                                                             |
| `get_signal_playbook` | READ        | `signal_template_key?`                                                                                                                               | What a signal means and who to contact. Read the setup's template `key` via `signal_setup_id`. Same content as `sillage://playbooks`.                                                                             |

## Accounts, people & content

| Tool                    | Class | Key params                                                                                     | Notes                                                                                                                                    |
| ----------------------- | ----- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `list_company_mappings` | READ  | `company_ids?`, `persona_id?`, `latest?`, `page?`                                              | One mapping per persona per company, a new one each re-map. Current mapping of a company: `company_ids` + `persona_id` + `latest: true`. |
| `get_company_mapping`   | READ  | `mapping_id`                                                                                   | The mapped people (each `id` is a lead id).                                                                                              |
| `get_company`           | READ  | `company_id`                                                                                   | Workspace company id (same as list member / lead / mapping). Enrichment fields are null until enriched.                                  |
| `get_lead`              | READ  | `lead_id`                                                                                      | The person behind a signal or a people-list member: profile, `experiences`, current `company`, `email_status`, `enrichment_status`.      |
| `search_companies`      | READ  | `name?` and/or `domain?`, `limit?`                                                             | A named company's workspace `id` (≤50 hits, no paging). Only companies already in the workspace.                                         |
| `search_leads`          | READ  | company filters, `created_at_from/to?`, `countries?`, `cities?`, `count_only?`, `sort?`, `cursor?`, `limit?` | Leads already in the workspace (matched on their current company); `count_only: true` returns `data.total`.                |
| `enrich_lead`           | TRIGGER, BILLED | `lead_id`, `fields` (`email` / `phone`)                                              | Background lookup; only what is found is charged. Needs the free trial. Poll `get_lead` → `enrichment_status` until not `pending`.        |
| `update_lead`           | PATCH | `lead_id` + `status?` / `owner_email?` (`null` unassigns)                                      | The lead's pipeline status and owner.                                                                                                    |
| `set_company_linkedin_page` | PATCH | `company_id`, `linkedin_url`                                                               | Confirms or corrects a company's LinkedIn page (its `identification`). 409 when another workspace company uses that page.               |

## Prompts & resources

- **Prompts:** `sillage_v2_onboarding` (guided setup), `sillage_v2_targeting_interview` (structured
  targeting interview), `sillage_v2_list_signal_setup` (set up a signal that watches a list).
- **Resources:** `sillage://setup-state` (same checklist as `get_setup_state`), `sillage://playbooks`,
  `sillage://glossary`.

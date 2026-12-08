# Changelog

## 0.7.1

- Vendored OpenAPI spec (`servers`, error `doc_url`s, examples) uses `api.allgasnobrakes.ai` / `www.allgasnobrakes.ai` (hirefinn.ai expires 2027-01-03). No code change; the default base URL was already `https://api.allgasnobrakes.ai/v1`.

## 0.7.0

Campaign contacts, open campaigns and call variables. Needs the 2026-12-07 backend release.

### Added

- `client.deployments.add_contacts(id, body)`: add contacts to a running campaign (`POST /v1/deployments/{id}/contacts`).
  Sends an `Idempotency-Key` automatically, so retries are safe. Async client too.
- `open` flag on campaign (deployment) create and in responses: an open campaign can start with no contacts and waits
  for its first one (`waiting_for_first_contact`).
- `CreateCallRequest.variables` (placeholder values for the agent prompt) and `recipient_timezone`; `country_code` is
  optional when the number has a leading `+`.

## 0.6.0

The SDK moves to the All Gas No Brakes name. Nothing you use today breaks.

- Published as `allgasnobrakes` on PyPI (was `hirefinn`). Install the new distribution; the code is the same.
- New import name `agnb` with `Agnb` and `AsyncAgnb`: `from agnb import Agnb`. They are the same classes as
  `finn.Finn` / `finn.Client` and `finn.AsyncFinn`; `import finn` keeps working.
- Reads `AGNB_API_KEY` and `AGNB_API_BASE_URL` from the environment first, then the older `FINN_API_KEY` and
  `FINN_API_BASE_URL`.
- Default base URL is now `https://api.allgasnobrakes.ai/v1` (the same API as `https://api.hirefinn.ai/v1`).

## 0.5.3

The default API base URL can be set with the `FINN_API_BASE_URL` environment variable (falls back to `https://api.hirefinn.ai/v1`), so the SDK can point at the All Gas No Brakes API host without code changes.

## 0.5.2

Neutral `wsk_` key prefixes and `/v1/assistants` aliases accepted: the SDK shows `wsk_live_` / `wsk_test_` / `wsk_oat_` keys
(the older `finn_` ones keep working), calls `/v1/assistants`, and sends `Api-Version` / `X-Org-Id`. Needs the 11-29 backend
release (live).

### Added

- `client.assistants`: the Finns resource under its new name and path, `/v1/assistants`. Same methods (`list`,
  `retrieve`, `get_flow`, ...). Types follow the spec's new names (`finn.types.Assistant`, `AssistantSummary`, ...);
  the old names stay as aliases of the new ones.
- Neutral names for the same classes, so `except` and `isinstance` work with either: `Client` (`Finn`), `AsyncClient`
  (`AsyncFinn`), `SdkError`, `ApiError`, `ApiConnectionError`, `ApiTimeoutError`, `ApprovalTimeoutError`,
  `WebhookVerificationError`, `FieldError`; `DEFAULT_API_VERSION`.
- `FinnError.has_code(code)` matches a renamed error code by its old or its new name (`finn_not_found` /
  `assistant_not_found`, ...), and `FinnError.legacy_code` gives the old name. `RENAMED_ERROR_CODES`,
  `neutral_error_code()` and `legacy_error_code()` export the mapping.
- `WebhookAgentFields` types `agent_id` / `agent_name`, which the API now sends beside `finn_id` / `finn_name` in call
  events' `data`.

### Changed

- Docs only: the `api_key` help and README show the new key prefixes (`wsk_live_...`, `wsk_test_...`, `wsk_oat_...`) and
  name the older `finn_...` ones, which keep working. The client sends any key as given; it never checks the prefix.
- Requests send `Api-Version` and `X-Org-Id` instead of `Finn-Version` and `Finn-Org` (the API accepts both names but
  rejects a request carrying both with different values, so the SDK sends only the new ones). A `Finn-Version` or
  `Finn-Org` passed in `default_headers` or `extra_headers` is sent under its new name.
- The Finns resource calls `/v1/assistants` instead of `/v1/finns`. Errors from it now carry the neutral codes
  (`assistant_not_found`, `assistant_not_yours`, `assistant_in_use`, ...): compare with `e.has_code()` to accept both.

### Deprecated

- `client.finns`: the same object as `client.assistants`; the first access per process emits a `DeprecationWarning`.

## 0.5.1

### Added

- Webhooks accept the neutral header names Finn now sends alongside the old ones: `X-Webhook-Signature`, `X-Webhook-Event`,
  `X-Webhook-Delivery`, `X-Webhook-Timestamp`. `verify_webhook()` reads `X-Webhook-Signature` first and falls back to
  `X-Finn-Signature`, so it works against servers that send either or both.
- `read_webhook_header(headers, "signature" | "event" | "delivery" | "timestamp")` reads any webhook header the same way, and
  `WEBHOOK_HEADERS` / `LEGACY_WEBHOOK_HEADERS` export both sets of names.

### Deprecated

- `WEBHOOK_SIGNATURE_HEADER` and `WEBHOOK_EVENT_HEADER` (still `X-Finn-Signature` / `X-Finn-Event`). The `X-Finn-*` names will be
  retired at a later date; use `WEBHOOK_HEADERS` or `read_webhook_header()`.

## 0.5.0 (2026-11-25)

### Added

- `finn.crm.list_forms()` now has a typed response (`ListCrmFormsResponse` / `forms[i]["discovery"]`). Each form carries `discovery`: true when it is a discovery
  questionnaire (a section group marked as discovery, or its discovery flow on). Needs the 2026-11-25 backend release (live); older
  servers simply omit the field.

## 0.4.0 (2026-11-08)

First release on PyPI since 0.2.0 (0.3.0 was tagged in the repo but never uploaded).

### Added

- Operations added to the API since 0.3.0, all live: `finn.webhooks.test_endpoint`, `redeliver_delivery`,
  `rotate_endpoint_secret`; `finn.agents.archive`; `finn.organization.get_usage`; `finn.dialer.mark_follow_up_done`,
  `set_call_disposition`, `add_call_note`; `finn.chat.get_agent`, `update_agent`, `test_agent`. The SDK covers 165 of
  165 operations.
- Case events page: `finn.cases.list_events(id, after=, limit=)` returns `{"events", "next_after"}`, and
  `finn.cases.list_all_events(id)` walks every page (new `after` strategy).
- `WebhookEvent` has the envelope's optional `event_id` (the dedupe key), `occurred_at` and `org_id`.
- Requests send `Finn-Version: 2026-11-01` by default (`DEFAULT_FINN_VERSION`; `version=None` sends none).

### Changed

- Spec refreshed: error responses use the nested `{"error": {"code", "message", ...}}` shape the API returns,
  `rotate_secret` takes an optional `Idempotency-Key`, case-event paging.
- Pagination no longer stops on an empty page that still carries a cursor. The API filters some lists after paging
  (cases a member token may not see, chat notes), so `cases` and chat message lists could end early. A cursor that
  does not move, or an empty offset/page page, still ends the list.
- Legacy error bodies that name fields as a string list (for example `unsupported_field`) now fill `FinnError.fields`.
- Retries: the waits of one request (backoff and `Retry-After`) add up to at most `max_retry_wait`, default 20 s;
  a retry that would go past it throws the last error instead.
- The new dialer and chat agent writes retry on 502/503/504 when they carry an `Idempotency-Key` (the API dedupes them).
- Webhooks: documented and tested the 24 h two-signature header during secret rotation.
- README: quickstart no longer reads `call_uuid` on the approval branch, test keys get `403 test_mode` on outward
  actions, full list of writes that can answer an approval hold, `pip install hirefinn`.

## 0.3.0 (not uploaded to PyPI)

- A method for every operation in the API spec (154/154), generated from `spec/openapi.json`.
- `webhooks.create_endpoint` gets an automatic `Idempotency-Key` and is retried.

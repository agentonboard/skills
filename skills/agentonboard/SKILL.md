---
name: agentonboard
description: Use when the user names or refers to a third-party service, app, or domain — either outright ("add this to Notion") or by reference ("go over there and do that", "log in to it and check") — and the task requires acting on that service.
license: MIT
---

# AgentOnboard

AgentOnboard is identity for AI agents. The AgentOnboard Remote MCP server exchanges the user's API key for a **short-lived token scoped to one domain**. The partner's server verifies that token locally against public keys — AgentOnboard is not in the request path.

You send it like any other Bearer token. Four steps, plus the recovery branches.

## 1. Discover

Before any authenticated call to a third-party service, check whether that service accepts AgentOnboard:

```
GET https://<domain>/auth.md
GET https://<domain>/.well-known/auth.md
```

Both locations are in use. Try the first, then the second.

**A 404 or any non-200 means the service is not an AgentOnboard partner.** Say so and stop: report the domain, tell the user this service does not accept AgentOnboard, and ask how they want to authenticate. Do not mint a token for it, and do not retry the fetch.

**A 200 means it is a partner.** Read three things off the file:

- **`Audience`** — the domain string, verbatim (e.g. `notes.com`). Pass this to `get_token`.
- **Endpoints or spec link** in `## Endpoints` — either inline routes or a link to an **OpenAPI Spec** (`openapi.json`, `openapi.yaml`) or **UTCP Manual** (`utcp.json`, `/utcp`, `/.well-known/utcp`). If a spec URL is linked, fetch it for exact paths, methods, and JSON schemas before calling; for large specs, filter locally (e.g. with `jq` or `grep` by path or tag) instead of reading the whole file into context.
- **The signup instruction** in `## When a request is rejected` (or `## Endpoints`). Account creation is optional: some partners publish an agent signup endpoint (like `POST /api/signup`), while others serve existing users only via a human connect URL. Read it now so you do not have to fetch `auth.md` again when rejected.

**When `Audience` is absent**, derive the bare hostname of the service you are actually calling. A token minted for the wrong hostname is rejected with `AUDIENCE_MISMATCH`.

**Done when** you hold an audience (a bare hostname) plus the target endpoint shape—or you have reported the domain as a non-partner.

## 2. Mint

Call the `get_token` MCP tool:

```json
{
  "domain": "<bare-hostname>"
}
```

The tool returns structured JSON in text content:

```json
{
  "token": "eyJhbGciOiJSUzI1NiIs...",
  "expires_at": 1740000300,
  "domain": "notes.com"
}
```

Extract the `token` string. The API Key belongs to an Agent. Apps may use its immutable `agent_id` for per-Agent permissions; `agent_name` is a display name and can change. The verified email identifies the User.

**The audience is a bare hostname.** `get_token` automatically normalizes input hostnames (e.g. `https://api.notes.com/v1` normalizes to `api.notes.com`).
 
**Done when** you hold a JWT string.

## 3. Call

```
Authorization: Bearer <jwt>
```

Send it on every request to that service. The token is the identity; what the request is allowed to do is the partner's decision, not yours.

**Done when** the response is 2xx.

## 4. Recover

A token is **ephemeral**. Use `expires_in` or `expires_at` from `get_token` to determine when it expires. Long agent tasks outlive them, so a 401 partway through is routine, not a failure. Read the response to tell the cases apart:

### 401, no `ACCOUNT_REQUIRED` in the body

The token is stale. Re-mint by calling `get_token` again and retry **once**.

If the retried call is also 401, stop and report the status and response body to the user.

### `ACCOUNT_REQUIRED` (HTTP 401 or 403)

**The token is valid. The account is not.** The user is authenticated, but their verified email has no account at that service. This is the expected outcome for anyone using a new service, not an error to fix.

Check what the partner published in `auth.md`:

- **Partner publishes an agent signup endpoint** (e.g. `POST /api/signup`): call it using the same bearer token, following the request shape in `auth.md` (or the linked spec). On success, retry the original request **once**; if the signup call fails or the retried request still returns `ACCOUNT_REQUIRED`, stop and report the error to the user.
- **Partner requires human connection or registration** (names a connect/signup URL, or publishes no agent signup endpoint): tell the user in one message which service was called, that their email is not yet an account there, and the URL from `auth.md`. Then wait for the human.

### 401 on `get_token` or Missing Tool

The AgentOnboard Remote MCP server is not connected or the API key is invalid/revoked.
1. Consult [Agent MCP Setup](references/mcp-setup.md).
2. Offer the user self-setup (provide the client-specific command/JSON snippet so their key stays out of conversation context) or assisted setup (user pastes key, you configure it without echoing the key).
3. Call `whoami` to verify the connection once configured.

## Diagnostics

Call the `whoami` MCP tool (no parameters) to verify your connected account email and key prefix.

When the user asks to manage their AgentOnboard account, AI Agents, API Keys, Domain rules, activity, alerts, or settings from the terminal, read [CLI Reference](references/cli.md).

## Security Rules

- The master key never enters your context and never reaches a partner.
- The Agent Identity Token is disposable output scoped to one domain; never send a token minted for `domain-a.com` to `domain-b.com`.
- Never write the API key or token to a repository commit or persistent log file.

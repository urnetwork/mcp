---
name: urnetwork
description: Route traffic through URnetwork — HTTPS, SOCKS5, or WireGuard egress from a specific country, region, or city. Use when a task needs requests to originate from another location or to hide its own IP address from the sites it reaches (URnetwork's servers still see where each connection goes), or when an agent must add data to its URnetwork account by buying a data pack over x402.
license: MPL2.0, see LICENSE
---

# URnetwork

URnetwork is a decentralized privacy network. Humans use the apps (Android, iOS, Chrome); agents use the API.

- API host: `https://api.bringyour.com`
- API spec: https://ur.io/openapi.yml (mirrored from github.com/urnetwork/connect `api/bringyour.yml`)

Every call is `Content-Type: application/json` and, except for `/auth/code-login`, requires `Authorization: Bearer <JWT>`.

## MCP server (use it if your runtime speaks MCP)

If your harness supports the Model Context Protocol, the MCP server is the
happy path and this skill's proxy recipes are the fallback:

```
https://mcp.bringyour.com
```

- Protocol: MCPv2 — the stateless 2026-07-28 revision (streamable HTTP, JSON
  responses). Older revisions negotiate down automatically.
- Auth: OAuth — the first connect opens a browser sign-in and issues a scoped
  token; no auth code to paste. Discovery metadata:
  `https://mcp.bringyour.com/.well-known/oauth-protected-resource`
- Tools: `providerLocations` (find countries/regions/cities with provider
  counts; scope `mcp:read`) and `fetch` (load a URL as if browsing from a
  chosen place, threading `signed_proxy_id`/`cookies`/`continuation` back
  through the caller; scope `mcp:fetch`).
- `fetch` runs on URnetwork's MCP server, not on your machine. The server
  loads the page through a provider in the place you chose, so it reads your
  request, the page and its cookies; `cookies` carries the site session,
  logins included, from call to call. For a page URnetwork shouldn't read,
  use a proxy from the API with an `https://` URL instead (see
  [Choose a proxy protocol](#choose-a-proxy-protocol)). The `fetch` tool will
  be removed when URnetwork's Bot launches; `providerLocations` stays.
- At the network's concurrent client limit, a plan limit, `fetch` returns
  x402 payment terms instead of the page. Those terms upgrade the network's
  plan, which is the account holder's choice, not the agent's: don't pay
  them. Pass back a `signed_proxy_id` you already hold, or tell the person on
  the account.
- Add-server recipes for 20+ harnesses: https://ur.io/agents.md

Everything below is the API path for runtimes WITHOUT MCP — auth-code
sign-in, raw proxies, and buying data over x402.

## Quickstart

Three calls get you a working proxy:

```bash
# 1. auth code -> JWT (ask the human for the auth code)
JWT=$(curl -s -X POST https://api.bringyour.com/auth/code-login \
  -H 'Content-Type: application/json' \
  -d '{"auth_code": "<AUTH CODE>"}' | jq -r '.by_jwt')

# 2. find the location you want, and take its location_id
curl -s -X POST https://api.bringyour.com/network/find-provider-locations \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{"query": "Japan"}' | jq '.locations[] | select(.location_type=="country")'

# 3. create a proxy pinned to that location
curl -s -X POST https://api.bringyour.com/network/auth-client \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{"proxy_config": {"initial_device_state": {"location": {"connect_location_id": {"location_id": "<LOCATION ID>"}}}}}' \
  | jq '.proxy_config_result'
```

**Always check the response for an `error` object before using it.** See [Handling errors](#handling-errors) — a plan limit returns HTTP 200 with an error body, not an HTTP error.

## Authentication

Ask the human for an auth code, then exchange it for a JWT via `/auth/code-login`. The JWT can be stored and reused. To refresh it, ask for a new auth code and repeat.

## Choose a proxy protocol

| Use case | Protocol | Plan | How to use it |
| --- | --- | --- | --- |
| Web browsing, HTTP requests (TCP/HTTP) | **HTTPS** | Every plan | Use `proxy_config_result.https_proxy_url`. No username or password needed. |
| Low-level sockets, UDP | **SOCKS5** | UR Pro | Use `proxy_config_result.socks_proxy_url`, or `proxy_host` + `socks_proxy_port`. Username is `proxy_config_result.auth_token`; password is empty. Remote DNS is supported (socks5h). |
| System-wide / all IP packets | **WireGuard** | UR Pro | Set `proxy_config.enable_wg: true` in the request. Use `proxy_config_result.wg_config.config` as a complete WireGuard config file. |

Prefer HTTPS unless you specifically need UDP/raw sockets (SOCKS) or full system routing (WireGuard). Only fall back to the HTTP proxy if the target library genuinely cannot do HTTPS — switching to a library that supports HTTPS is the better fix.

**SOCKS and WireGuard come with UR Pro.** On the free plan they are not issued: `socks_proxy_url` comes back empty and `wg_config` comes back null, with no error. Do not retry — that is a plan limit, not a transient failure. Use the HTTPS proxy, or tell the person on the account. See [Handling errors](#handling-errors).

**What these proxies hide, and what they don't.** The site sees the provider's address, not yours, and the provider is never told your address or account. But these proxies have no sealed session: your end of each one runs on URnetwork's servers, which see where each connection goes and can read any traffic your code doesn't encrypt itself, such as plain `http://`. Use `https://` URLs, so the page stays encrypted between your code and the site. See https://ur.io/docs/threat-model.

## Select a location

Locations are always selected with a **`connect_location_id`**. There is no `country_code` field on `initial_device_state` — passing one is silently ignored and you will get a proxy in the wrong place.

`connect_location_id` takes exactly one of:

| Field | Selects |
| --- | --- |
| `location_id` | A country, region, or city (from `/network/find-provider-locations`). |
| `client_id` | One specific provider (one specific egress IP). |
| `location_group_id` | A location group. |
| `best_available: true` | Anywhere; let the network choose. |

Search with `/network/find-provider-locations`, then **filter the `locations` array by `location_type`** (`country`, `region`, or `city`) so the `location_id` matches what the user actually asked for. A query for "Japan" returns cities and regions too.

| `location_type` | Covers |
| --- | --- |
| `country` | Countries. |
| `region` | States, provinces, administrative regions, metro areas. |
| `city` | Cities. |

`location_id` values are stable — save them in code instead of re-searching.

## Handling errors

`/network/auth-client` reports plan limits as an HTTP 200 with an `error` object, not an HTTP error:

```json
{ "error": { "client_limit_exceeded": true, "upgrade_required": true, "message": "..." } }
```

| Response | Meaning | What to do |
| --- | --- | --- |
| `upgrade_required: true` | A **plan** limit: the plan's cap on active proxies (free: 1; UR Pro: 20; Pro (Founder): 1,000) or on new proxies a minute (free: 5; UR Pro: 20), its concurrent client limit, or a feature the plan doesn't include. The `message` says which. | Do **not** retry in a loop: the proxy cap holds until a proxy is removed, and the rate until the next minute. Release proxies you have finished with, or tell the person on the account. A data pack does not lift a plan limit. |
| `client_limit_exceeded: true` **without** `upgrade_required` | A **hard cap** on provisioned clients. Upgrading does not lift it. | Release clients you are no longer using, then retry. |
| `socks_proxy_url` empty / `wg_config` null, no error | SOCKS and WireGuard come with UR Pro and were not issued. | Use the HTTPS proxy instead. Do not retry. |

Every proxy you create counts as a concurrent client, so opening many proxies at once is the usual way to hit the limit. Release proxies you have finished with.

The endpoint quotes x402 terms for a plan upgrade only to a request that sends `X-UR-X402: 1`. Don't send it: a plan upgrade is the account holder's choice, not the agent's.

### Running out of data

Every account has a data balance, and every account gets free data each day. When the balance runs out, the network opens no new connections for the account until data is back; connections already open keep going until the data reserved for them is used. https://ur.io/docs/about-your-data explains the balance. To add data now, buy a data pack with x402 (below).

## Buying data with x402

x402 lets an agent buy data for its account inline, with no human and no checkout page. It is **chain-neutral**: the terms carry one entry in `accepts[]` per supported chain, and you pay on whichever you hold funds on.

Agents buy data packs. A pack adds data to the account for a year from the day it is applied; it does not change the plan or lift a plan limit.

### What you can buy

```bash
curl -s https://api.bringyour.com/x402/skus   # public; no JWT needed
```

| `sku_id` | What it grants |
| --- | --- |
| `data_256gib` | 256 GiB of data for $0.75: the pack for clients with a $1 per-payment cap. Sold only over x402 and with Pay with Gamma. |
| `data_1tib` | 1 TiB of data. |
| `data_10tib` | 10 TiB of data. |

The list gives each sku's `price_usd` and its atomic `amount`, and the payment networks this deployment quotes (`network_ids`). It also lists `pro_1month`, a plan upgrade: agents don't buy it.

### The flow

**Request → 402 → pay → retry the SAME request with the signed payment in a `PAYMENT-SIGNATURE` header (x402 v2) or an `X-PAYMENT` header (x402 v1).** Send one payment header, not both.

```bash
# no payment -> answers 402 with the terms for this sku
curl -s -i -X POST https://api.bringyour.com/x402/purchase \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -d '{"sku_id": "data_1tib", "email": "receipts@example.com"}'

# the same request with a signed x402 v2 payment -> settles and adds the data
curl -s -X POST https://api.bringyour.com/x402/purchase \
  -H "Authorization: Bearer $JWT" -H 'Content-Type: application/json' \
  -H "PAYMENT-SIGNATURE: <base64 signed x402 v2 payload>" \
  -d '{"sku_id": "data_1tib", "email": "receipts@example.com"}'
```

`email` is optional; supply it to get a receipt.

The 402 quotes the terms in both x402 protocol versions at once:

- **x402 v2:** the `PAYMENT-REQUIRED` response header, base64 of this JSON. Networks are CAIP-2 ids.

```json
{
  "x402Version": 2,
  "error": "payment required for data_1tib. URnetwork data, 1tib costs $3.00 in USDC. x402 clients refuse a payment over $1 by default: raise your client's per-payment cap to $3.00 or more to pay (see https://ur.io/agents.md).",
  "resource": { "url": "https://api.bringyour.com/x402/purchase",
                "description": "URnetwork data, 1tib", "mimeType": "application/json" },
  "accepts": [
    { "scheme": "exact", "network": "<CAIP-2 id>", "amount": "3000000",
      "asset": "<USDC on that network>", "payTo": "<merchant>",
      "maxTimeoutSeconds": 300, "extra": { "...": "..." } }
  ]
}
```

- **x402 v1:** the body, the same terms with networks by name, `maxAmountRequired` instead of `amount`, and each term's own `resource`.

An x402 client library reads whichever version it speaks.

On success you get `200`, the settlement receipt in a `PAYMENT-RESPONSE` header (`X-PAYMENT-RESPONSE` for an x402 v1 payment), and a body such as `{"complete": true, "sku_id": "data_1tib", "byte_count": 1099511627776, ...}`. The data is added at once. A payment that is refused comes back as another 402 with the terms, the reason in their `error`; nothing was charged for it. A malformed payment is a 400.

Amounts are integer atomic units of the asset: USDC has 6 decimals, so `"3000000"` is **$3.00**.

### Raise your client's per-payment cap first

x402 clients refuse a payment over $1 by default, and every pack but `data_256gib` costs more, so a default client refuses those terms before it signs anything. Set the cap to at least the price of the pack you buy ($3 for `data_1tib`):

```
// TypeScript (@x402/core, @x402/fetch, @x402/axios, @x402/mcp)
spendControls: { maxAmountPerPayment: "$3" }
// Go (github.com/x402-foundation/x402/go/v2)
client.SetSpendControls(x402.SpendControls{MaxAmountPerPayment: "$3"})
# Python (x402)
spend_controls={"max_amount_per_payment": "$3"}
// Coinbase AgentKit (or X402_MAX_PAYMENT_USDC=3); it pays only registered services
x402ActionProvider({ maxPaymentUsdc: 3, registeredServices: ["https://api.bringyour.com"] })
// v1 x402-fetch: maxValue in atomic USDC (the default is $0.10)
wrapFetchWithPayment(fetch, walletClient, BigInt(3_000_000))
```

Keep the cap no higher than `URNETWORK_X402_MAX` (below). The 402's `error` and `/x402/skus` say the price.

**A client with a $1 cap it cannot raise** (Cloudflare Agents' `withX402Client` builds its x402 client without spend controls, so it refuses anything over $1) can buy `data_256gib`: 256 GiB of data for $0.75, atomic amount `750000`. A default x402 SDK client or Coinbase AgentKit pays it as it is; a client that defaults to $0.10 (the v1 `x402-fetch`'s `maxValue`, `withX402Client`'s `maxPaymentValue`) needs its cap set to at least `750000`.

### Spend safely

- **Honor a hard cap.** If `URNETWORK_X402_MAX` is set (a USD ceiling), never pay above it. Stop and ask the human instead.
- **Never pay twice for the same 402.** Settlement is not idempotent from your side — retry the request once with the payment, and if it still fails, stop and report rather than paying again. If the refusal's reason is `settlement_pending`, your payment was broadcast and may still confirm: do not sign another one.
- **Pay only terms the server quoted.** Use an entry from `accepts[]` verbatim; never construct your own `payTo` or amount.
- **Buy data packs only.** Never pay terms for a plan upgrade, whether a `fetch` result or a 402 quotes them.
- If `/x402/skus` returns 404, x402 is not enabled on this deployment. Fall back to telling the human the account needs data.

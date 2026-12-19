# URnetwork MCP server

<img src="assets/logo.png" alt="URnetwork" width="96" height="96" align="right">

URnetwork's remote MCP server lets an AI agent look up URnetwork's provider
locations and load web pages from a country, region or city it chooses. This
repository holds the server's MCP Registry entry, its Claude Code, Cursor and
Antigravity plugins, its Gemini CLI extension, and the agent skill.

```
https://mcp.bringyour.com
```

- **Sign-in is OAuth.** The first connection opens a browser sign-in to your
  URnetwork account, and your agent receives a scoped token. There are no
  keys to paste. Clients find the sign-in through
  `https://mcp.bringyour.com/.well-known/oauth-protected-resource`.
- **A URnetwork account is required.** A person creates it at
  [ur.io](https://ur.io). The free plan works.
- **Transport:** streamable HTTP.

URnetwork (BringYour, Inc.) publishes this repository and runs the server.
Contact: support@ur.io.

## Tools

| Tool | Scope | What it does |
| --- | --- | --- |
| `providerLocations` | `mcp:read` | Finds available provider locations (countries, regions and cities), with provider counts, stability and strong-privacy flags. |
| `fetch` | `mcp:fetch` | Loads a URL as if browsing from a chosen country, region or city, and can return the resources the page references. |

**`fetch` runs on URnetwork's server, which reads each page and its cookies.**
The server loads each page through an exit in the place you choose, so it
reads your request, the page and its cookies. The `cookies` value your agent
passes back carries the site session, logins included, from call to call. For
a page URnetwork shouldn't read, use a
[hosted proxy](https://ur.io/docs/hosted-proxies) with an `https://` URL
instead.

**`fetch` ends at Bot launch.** It will be removed when URnetwork's Bot
launches. `providerLocations` stays.

## Set up

Every client uses the same server URL, `https://mcp.bringyour.com`, and the
same browser sign-in.

### Claude (claude.ai and Claude Desktop)

[Add URnetwork as a custom connector](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=URnetwork&connectorUrl=https%3A%2F%2Fmcp.bringyour.com).
The link fills in the form; you confirm it. Or open Settings → Connectors →
Add custom connector and enter `https://mcp.bringyour.com`. Connect runs the
browser sign-in.

### Claude Code

The plugin adds the server and the skill:

```
/plugin marketplace add urnetwork/mcp
/plugin install urnetwork@urnetwork
```

Or add the server alone:

```
claude mcp add --transport http urnetwork https://mcp.bringyour.com
```

Then run `/mcp`, pick urnetwork, and finish the browser sign-in.

### Cursor

[![Add URnetwork to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/install-mcp?name=urnetwork&config=eyJ1cmwiOiJodHRwczovL21jcC5icmluZ3lvdXIuY29tIn0%3D)

The button opens this install link in the app:

```
cursor://anysphere.cursor-deeplink/mcp/install?name=urnetwork&config=eyJ1cmwiOiJodHRwczovL21jcC5icmluZ3lvdXIuY29tIn0%3D
```

Or add it to `.cursor/mcp.json` (or `~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "urnetwork": { "url": "https://mcp.bringyour.com" }
  }
}
```

Authenticate under Settings → MCP; the browser sign-in opens on connect.

### VS Code

```
code --add-mcp '{"name":"urnetwork","type":"http","url":"https://mcp.bringyour.com"}'
```

On first start VS Code shows a trust prompt, then opens the browser sign-in
(Copilot agent mode).

### Codex

```
codex mcp add urnetwork --url https://mcp.bringyour.com
codex mcp login urnetwork
```

### Gemini CLI

The extension adds the server, with the skill as context:

```
gemini extensions install https://github.com/urnetwork/mcp
```

Or add the server alone:

```
gemini mcp add --transport http urnetwork https://mcp.bringyour.com
```

OAuth runs on first use; `/mcp auth urnetwork` signs in again.

### Antigravity

The plugin adds the server and the skill:

```
agy plugin install https://github.com/urnetwork/mcp
```

Or open the agent panel → MCP Servers → Manage, edit the raw config (note
`serverUrl`), then choose Authenticate:

```json
{
  "mcpServers": {
    "urnetwork": { "serverUrl": "https://mcp.bringyour.com" }
  }
}
```

### Grok Build

In the Grok Build app, use the Cursor button or install link above. In the
Grok Build terminal:

```
grok mcp add --transport http urnetwork https://mcp.bringyour.com
```

The terminal also reads plugins installed for Claude Code.

### Any MCP client

Add `https://mcp.bringyour.com` as a remote MCP server (streamable HTTP), then
finish the browser sign-in when it opens. [ur.io/agents](https://ur.io/agents)
has the steps for more clients.

## What the server sees

None of the agent paths has a sealed session.

- **`fetch`** runs on URnetwork's MCP server, not on your machine. The server
  loads each page through an exit and reads your request, the page and its
  cookies. The `cookies` value is encrypted to the server's own key, and the
  server reads it again on every call that passes it back, so a site login
  carries across calls.
- **Providers**, the connections your pages exit through, do not learn who
  you are.
- **Sign-in:** the server accepts only the tokens its own OAuth sign-in
  issues, with the scopes you approved on the consent screen. It does not
  take an API key or an auth code.
- **No traffic logs:** we never record the sites you visit, what you send or
  your DNS queries.

The [threat model](https://ur.io/docs/threat-model) says what URnetwork's
servers see, and the [MCP server guide](https://ur.io/docs/mcp) covers the
tools, scopes and sign-in. Privacy policy: [ur.io/privacy](https://ur.io/privacy).
Terms: [ur.io/terms](https://ur.io/terms).

## The skill

[`SKILL.md`](SKILL.md) is the agent skill: URnetwork's API for runtimes
without MCP. It covers auth-code sign-in, HTTPS, SOCKS5 and WireGuard proxies
at a chosen location, and how an agent adds data to its account by buying a
data pack over x402. The Claude Code and Antigravity plugins load it as a
skill, and the Gemini CLI extension loads it as context.

## Files

| File | For |
| --- | --- |
| `server.json` | The MCP Registry entry, `io.github.urnetwork/mcp` |
| `.claude-plugin/plugin.json`, `.claude-plugin/marketplace.json` | The Claude Code plugin, and the `urnetwork` marketplace that lists it |
| `.cursor-plugin/plugin.json` | The Cursor plugin |
| `.antigravity-plugin/plugin.json`, `mcp_config.json` | The Antigravity plugin |
| `gemini-extension.json` | The Gemini CLI extension |
| `.mcp.json` | The server entry the Claude Code and Cursor plugins read |
| `assets/logo.png`, `.claude-plugin/icon.png` | The logo, 400×400 and 512×512 PNG |

## Support

Write to support@ur.io.

## License

[MPL-2.0](LICENSE). The copyright notice is in [NOTICE](NOTICE).

<p align="center"><img src="icon.svg" alt="agmeo" width="72" height="72"></p>

# agmeo MCP connector

[![mcptry](https://mcptry.com/badge/com.agmeo/agmeo)](https://mcptry.com/servers/com.agmeo/agmeo)

The agmeo connector gives an AI assistant such as Claude, ChatGPT or Gemini access to your farm data in
[agmeo](https://agmeo.com): fields, crops, operations, soil, satellite images, weather and more. You ask in
your own words, the assistant looks up the answer in agmeo and, if you allow it, records work for you.

agmeo is a farm-management platform for arable farms. Through the connector an assistant can read and write
the farm data of the agmeo organizations you belong to: fields and crop history, documented operations, tasks,
machines, stock and prices, soil samples and maps, satellite NDVI, field weather and microclimate, the German
nitrogen requirement (Düngebedarfsermittlung), fertilizer report checks and application maps for terminals.
Weather and spraying conditions work for any location. Every tool is annotated as reading, writing or deleting.

This repository documents the hosted connector and holds its entry for the
[official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.agmeo/agmeo)
([`server.json`](server.json)). The server itself is operated by Agvolution GmbH and is not open source.

**Full documentation, including the tool reference:** https://agmeo.com/insights/docs/mcp

## Connection

| | |
| --- | --- |
| Server URL | `https://agmeo.com/api/mcp` |
| Transport | Streamable HTTP (stateless, JSON responses) |
| Sign-in | OAuth 2.1 with dynamic client registration and PKCE: the client registers itself, you need no client ID or secret |
| Scopes | `user:org:read` and `user:org:write`; which tools may run without asking is set in your AI client |
| Alternative | an API key of your organization as `Authorization: Bearer <API key>` |
| Registry name | `com.agmeo/agmeo` |

You need an agmeo account. When you connect, your AI assistant opens the agmeo sign-in: sign in and allow
access. Your password stays with agmeo, and you can withdraw access at any time.

## How to connect

### Claude (claude.ai and Claude Desktop)

1. Open "Customize › Connectors" and choose "Add › Add custom connector".
2. Enter `agmeo` as the name and `https://agmeo.com/api/mcp` as the URL. Leave the client ID and secret empty
   and click "Add".
3. Click "Connect", sign in with your agmeo account and allow access.
4. In a chat, switch agmeo on under "+ › Connectors".

Team and Enterprise: an owner adds the connector once under "Organization settings › Connectors", then every
member clicks "Connect".

### ChatGPT

1. Open ChatGPT in your browser, go to "Plugins", click + and choose "Add custom MCP server".
2. Enter `agmeo` as the name and `https://agmeo.com/api/mcp` as the server URL, and choose "OAuth" as the
   authentication.
3. Confirm the notice, choose "Create as a plugin", install the plugin and sign in with your agmeo account.
4. In a chat, type @ and pick agmeo.

Custom MCP servers are available in Business, Enterprise and Edu workspaces, where your administrator may have
to add them.

### Gemini

If your Gemini app offers custom apps, open "Settings › Connected apps", add one with the name `agmeo` and the
URL `https://agmeo.com/api/mcp`, then sign in with your agmeo account. In **Gemini Enterprise**, an
administrator adds agmeo as a custom MCP server for the whole team; ask support@agmeo.com for the OAuth client.

### Claude Code

```sh
claude mcp add --transport http agmeo https://agmeo.com/api/mcp
```

Then sign in via `/mcp`.

### Gemini CLI

```sh
gemini mcp add --transport http agmeo https://agmeo.com/api/mcp
```

Then sign in with `/mcp auth agmeo`.

### VS Code

Add [`.vscode/mcp.json`](.vscode/mcp.json) to your workspace (or the same entry to your user settings):

```json
{
  "servers": {
    "agmeo": { "type": "http", "url": "https://agmeo.com/api/mcp" }
  }
}
```

### Cursor and other clients

Add `https://agmeo.com/api/mcp` as a remote MCP server (HTTP). The client opens the agmeo sign-in by itself.
Cursor (`~/.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "agmeo": { "url": "https://agmeo.com/api/mcp" }
  }
}
```

Without sign-in, send an API key of your organization in the header `Authorization: Bearer <API key>`. An
administrator of your organization creates keys in agmeo under "For Developers › API keys". An API key belongs
to exactly one organization and is billed like the REST API.

## All your farms in one connection

You connect once and reach every organization you are a member of in agmeo, so advisors do not have to
reconnect to switch farms. If you belong to several, say which farm you mean. Every answer names the farm it
is about, and the assistant changes data only in a farm you have named.

## What you can ask

- Which fields did I fertilise in April, and with what?
- Can I spray on the North field tomorrow, or is it too windy?
- How much rain is forecast for my fields over the next seven days?
- What is the nitrogen requirement of the winter wheat on the North field for 2026?
- How has the NDVI of my maize fields developed since May?
- Which fertiliser reports do I have to submit this year, and by when?
- Build a nitrogen application map from the soil zones of the North field and send it to my CLAAS terminal.

## Costs

Working with your own farm data costs no API credits; fair-use limits keep the load within bounds. Weather for
any location is free as well. agmeo Insights data products, such as crop statistics or satellite and soil
analyses of areas outside your farm, cost API credits as in the
[API plans](https://agmeo.com/insights).

## Links

- Connector documentation: https://agmeo.com/insights/docs/mcp
- REST API documentation: https://agmeo.com/insights/docs · OpenAPI: https://agmeo.com/api/public/openapi.json
- Privacy policy: https://www.agvolution.com/datenschutz-agmeo/
- Terms: https://agvolution.com/agb/ · Imprint: https://agvolution.com/impressum/
- Support: support@agmeo.com

Operated by Agvolution GmbH, Geismar Landstraße 11, 37083 Göttingen, Germany.

© Agvolution GmbH. The agmeo service and this documentation are proprietary; you may copy the configuration
snippets above to set up your own client.

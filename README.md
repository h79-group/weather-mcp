# Weather InTouch — MCP Server

Give any AI agent live weather **and official government severe-weather warnings** — the one thing
generic weather integrations don't have.

**Weather InTouch** exposes a public [Model Context Protocol](https://modelcontextprotocol.io)
server so assistants and automation tools (Claude, ChatGPT, Cursor, n8n, Home Assistant, …) can
pull forecasts and **official CAP alerts** aggregated from national authorities in 7 countries —
each with mandatory source attribution.

> 🌐 **Endpoint:** `https://mcp.weatherintouch.com/mcp` (Streamable HTTP)
> 🔑 **Free, no key: New York only.** Choosing your own location is part of the paid plans (MCP access for paid plans is coming soon).
> 🏠 **More:** [weatherintouch.com](https://weatherintouch.com)

## Why this one

Most weather MCP servers are thin wrappers over a free forecast API. This one adds the piece nobody
else ships: **official government warnings (CAP)** from **NWS (US), ČHMÚ (CZ), DWD (DE), MET Norway
(NO), MSC (Canada), IMD (India), Met Éireann (IE)** — point-in-polygon matched, normalised, and
attributed. On the paid plans, ask _"are there any weather warnings for Prague this weekend?"_ and
your agent answers with the authoritative ČHMÚ warning, cited. The free tier lets you try the same
thing on New York with the National Weather Service feed.

## Tools

| Tool                    | Input                  | Returns                                                        |
| ----------------------- | ---------------------- | -------------------------------------------------------------- |
| `resolve_location`      | `query`                | Candidate coordinates (name, lat, lon, country)                |
| `get_forecast`          | `place` or `lat`+`lon` | Full forecast: current + daily + hourly + air quality + alerts |
| `get_current`           | `place` or `lat`+`lon` | Instant conditions only                                        |
| **`get_severe_alerts`** | `place` or `lat`+`lon` | **Official government warnings (CAP) with attribution**        |

Every tool accepts a place name or explicit `lat`/`lon`. **Free access serves New York only**: a
request for any other place is answered with the options to get it (the paid plans, or browsing any
place for free in the [Weather InTouch app](https://app.weatherintouch.com/)).

## Connect

**Claude Code**

```bash
claude mcp add --transport http weather-intouch https://mcp.weatherintouch.com/mcp
```

**Claude Desktop / Cursor / Windsurf** — add a remote MCP server by URL:

```
https://mcp.weatherintouch.com/mcp
```

**n8n / Home Assistant / any MCP client** — point the MCP (Streamable HTTP) node/integration at the
same URL. No credentials are needed for the free New York tier.

**Try it in the Inspector**

```bash
npx @modelcontextprotocol/inspector
# Transport: Streamable HTTP · URL: https://mcp.weatherintouch.com/mcp · Connect → List Tools
```

## Example

> **You:** Are there any weather warnings for New York right now?
>
> **Assistant** _(calls `get_severe_alerts` for New York)_ **:** The National Weather Service has
> issued a **High Wind Warning** for the New York City area this afternoon… _(source: NWS)_

## Data sources & attribution

Forecast: [Open-Meteo](https://open-meteo.com). Warnings: the respective national meteorological
authorities (CC BY 4.0 where applicable), surfaced with attribution on every alert.

## About

Built by [Weather InTouch](https://weatherintouch.com) — active weather monitoring, alerts, and
forecast-driven automation. Questions or a higher-volume / commercial integration?
See [weatherintouch.com](https://weatherintouch.com).

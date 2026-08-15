Welcome to the documentation for **bybit-go**, a Go client for the [Bybit V5 API](https://bybit-exchange.github.io/docs/v5/intro). The package provides a small map-based REST client, WebSocket helpers, demo-trading methods, and TradFi convenience functions.

## Start here

| Page | What it covers |
|---|---|
| [Getting Started](Getting-Started.md) | Installation, configuration, regions, and your first request. |
| [REST API](REST-API.md) | Market data, accounts, orders, positions, and request parameters. |
| [WebSocket](WebSocket.md) | Public/private streams, topics, callbacks, and reconnecting. |
| [Error Handling](Error-Handling.md) | HTTP errors, Bybit `retCode`, and safe response parsing. |
| [Demo Trading](Demo-Trading.md) | Demo clients, order flow, and demo funds. |
| [TradFi](TradFi.md) | Forex, metals, stock CFDs, indices, and TradFi helpers. |
| [Development](Development.md) | Examples, local checks, CI, and contributing. |

## Design at a glance

The client exposes direct wrappers around V5 endpoints and returns decoded JSON as `map[string]interface{}`. This keeps the SDK flexible when Bybit adds request fields: supply documented fields in the parameter map without waiting for an SDK model update.

```go
response, err := client.GetTickers(map[string]interface{}{
	"category": "linear",
	"symbol":   "BTCUSDT",
})
```

The trade-off is that callers should validate response types and inspect Bybit's `retCode`. See [Error Handling](Error-Handling.md) for a safe pattern.

## Choose the right entry point

| If you want to… | Start with |
|---|---|
| Read prices, candles, trades, or order books | [Getting Started](Getting-Started.md), then [REST API](REST-API.md) |
| Submit, amend, or cancel an order | [REST API](REST-API.md) and [Error Handling](Error-Handling.md) |
| Build real-time market or account updates | [WebSocket](WebSocket.md) |
| Validate an integration without production funds | [Demo Trading](Demo-Trading.md) |
| Work with gold, FX, stock CFDs, or indices | [TradFi](TradFi.md) |
| Change the SDK or run the project locally | [Development](Development.md) |

## Request lifecycle

```text
ClientConfig → NewClient → helper method / Request
                                  ↓
                    sign request and send HTTP request
                                  ↓
                 Go error? ── yes → handle or retry safely
                                  ↓ no
                     inspect response retCode and result
```

The same principle applies to every signed call: a nil Go error only confirms that the HTTP layer completed successfully. It does not by itself confirm that Bybit accepted the requested operation.

## Product categories

Bybit V5 requests frequently require `category`. Common values include `spot`, `linear`, `inverse`, and `option`. The SDK passes categories through without redefining Bybit's product rules. Use the category and symbols described by the current Bybit endpoint documentation and instrument metadata.

## Security baseline

- Store credentials in a secret manager or environment variables.
- Use a separate, least-privileged key for each application and environment.
- Start with `Demo: true` and small, bounded order sizes.
- Do not log signed headers, private keys, full account responses, or WebSocket authentication messages.
- Pin a tested SDK version in production and review release notes before upgrading.

## Important links

- [Repository README](../README.md)
- [Examples](../examples/README.md)
- [Official Bybit V5 API documentation](https://bybit-exchange.github.io/docs/v5/intro)
- [GitHub repository](https://github.com/tigusigalpa/bybit-go)

> This project is an API client, not trading advice. Test in the demo environment, restrict key permissions, and understand the exchange rules for every product you trade.

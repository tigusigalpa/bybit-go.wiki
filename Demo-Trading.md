The demo environment is the right place to validate request signing, order construction, response handling, and basic strategy plumbing before moving to production. It is not a guarantee that live liquidity, timing, permissions, or product availability will match.

## REST demo client

Set `Demo: true` on a regular client, or use `NewDemoClient`:

```go
demo, err := bybit.NewDemoClient(bybit.ClientConfig{
	APIKey:    os.Getenv("BYBIT_DEMO_API_KEY"),
	APISecret: os.Getenv("BYBIT_DEMO_API_SECRET"),
})
if err != nil {
	log.Fatal(err)
}
```

`DemoClient` embeds `*Client`, so it retains the regular REST helpers and adds demo-oriented convenience methods.

## What to validate in demo

Demo is useful for validating application behavior, including:

- credential loading and request signing;
- REST request/response parsing;
- WebSocket authentication and event routing;
- order creation, amendment, cancellation, and reconciliation paths;
- risk limits in your own strategy logic;
- monitoring, logging redaction, and incident alerts.

It should not be used as evidence that a live strategy will receive the same fills, latency, market depth, funding, availability, or trading conditions.

## Funding a demo account

```go
result, err := demo.ApplyForDemoFundsSimple("USDT", "10000")
if err != nil {
	log.Fatal(err)
}
fmt.Println(result)
```

For multiple coins or a specific adjustment type, use `ApplyForDemoFunds(adjustType, funds)` with `[]bybit.DemoFundRequest`.

## Demo-only account helpers

`DemoClient` also exposes helpers for demo account/API-key administration, spot-margin state, collateral information, and batch order operations. Some of these operations require an appropriately authorized mainnet client; consult the corresponding V5 API documentation before use.

## Typical safe test flow

1. Read server time and market data.
2. Request wallet balance and instrument details.
3. Submit a deliberately small order with a unique `orderLinkId`.
4. Check both the Go error and Bybit `retCode`.
5. Query open orders, executions, and positions to reconcile state.
6. Cancel or close the position as appropriate.

Record every test order's `orderLinkId`, submit time, returned order ID, response code, and final status. This produces a reliable audit trail and makes an interrupted test run easy to reconcile.

## Demo WebSocket

Use `Demo: true` in `WebSocketConfig` for the demo stream endpoint. For account updates, also set `IsPrivate: true` and provide demo API credentials.

```go
ws := bybit.NewWebSocket(bybit.WebSocketConfig{
	APIKey:    os.Getenv("BYBIT_DEMO_API_KEY"),
	APISecret: os.Getenv("BYBIT_DEMO_API_SECRET"),
	Demo:      true,
	IsPrivate: true,
})
```

See [WebSocket](WebSocket.md) for subscriptions and lifecycle management.

## Moving to production

Before changing `Demo: true` to production settings, require an explicit deployment configuration change rather than an ad-hoc code edit. Reconfirm API-key permissions, region, symbol availability, order-size constraints, monitoring thresholds, and operational approval for live trading.

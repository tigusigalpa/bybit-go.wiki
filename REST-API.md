All REST wrappers return `(map[string]interface{}, error)`. The parameter map is serialized as a query string for `GET` or as JSON for non-GET methods. Query keys are sorted before signing so signatures are deterministic.

```go
result, err := client.Request("GET", "/v5/market/tickers", map[string]interface{}{
	"category": "spot",
	"symbol":   "BTCUSDT",
})
```

Prefer the named helpers below for common endpoints. Use `Request` when a V5 endpoint is not wrapped yet.

## Request conventions

- `GET` parameters are URL-encoded and included in the signature.
- Non-GET parameters are JSON-encoded and included in the signature.
- Pass numbers and booleans only when the target V5 endpoint accepts them. For fields documented as decimal strings, pass strings to avoid unwanted precision changes.
- Use explicit `category`, `symbol`, and account parameters rather than relying on assumptions about a default account mode.

The SDK does not validate every exchange-specific parameter. The Bybit API remains authoritative for field names, bounds, account modes, and product availability.

## Market data

| Method | V5 path |
|---|---|
| `GetServerTime()` | `/v5/market/time` |
| `GetTickers(params)` | `/v5/market/tickers` |
| `GetKline(params)` | `/v5/market/kline` |
| `GetOrderbook(params)` | `/v5/market/orderbook` |
| `GetRPIOrderbook(params)` | `/v5/market/rpi-orderbook` |
| `GetOpenInterest(params)` | `/v5/market/open-interest` |
| `GetRecentTrades(params)` | `/v5/market/recent-trade` |
| `GetFundingRateHistory(params)` | `/v5/market/funding/history` |
| `GetHistoricalVolatility(params)` | `/v5/market/historical-volatility` |
| `GetInsurance(params)` | `/v5/market/insurance` |
| `GetRiskLimit(params)` | `/v5/market/risk-limit` |

```go
book, err := client.GetOrderbook(map[string]interface{}{
	"category": "spot",
	"symbol":   "BTCUSDT",
	"limit":    50,
})
```

## Orders

| Method | V5 path |
|---|---|
| `CreateOrder(params)` | `/v5/order/create` |
| `GetOpenOrders(params)` | `/v5/order/realtime` |
| `CancelOrder(params)` | `/v5/order/cancel` |
| `AmendOrder(params)` | `/v5/order/amend` |
| `CancelAllOrders(params)` | `/v5/order/cancel-all` |
| `GetHistoryOrders(params)` | `/v5/order/history` |

```go
order, err := client.CreateOrder(map[string]interface{}{
	"category":    "linear",
	"symbol":      "BTCUSDT",
	"side":        "Buy",
	"orderType":   "Limit",
	"qty":         "0.001",
	"price":       "30000",
	"timeInForce": "GTC",
})
```

The exchange determines which fields are required and valid for a category, account type, product, and order type. Always follow the current [Create Order reference](https://bybit-exchange.github.io/docs/v5/order/create-order).

### Cancel and amend flow

```go
amended, err := client.AmendOrder(map[string]interface{}{
	"category": "linear",
	"symbol":   "BTCUSDT",
	"orderId":  "your-order-id",
	"price":    "30100",
})

cancelled, err := client.CancelOrder(map[string]interface{}{
	"category": "linear",
	"symbol":   "BTCUSDT",
	"orderId":  "your-order-id",
})
```

Check `retCode` after each operation. A cancellation request being accepted does not make a local cache current; reconcile it with an order query or an authenticated WebSocket order update.

## Account and positions

Common account helpers include `GetWalletBalance`, `GetTransferableAmount`, `GetTransactionLog`, `GetAccountInfo`, and `GetAccountInstrumentsInfo`.

Position helpers include `GetPositions`, `SwitchPositionMode`, `SetTradingStop`, `SetLeverage`, `SetAutoAddMargin`, `AddOrReduceMargin`, `GetClosedPnL`, and `MovePosition`.

```go
positions, err := client.GetPositions(map[string]interface{}{
	"category": "linear",
	"symbol":   "BTCUSDT",
})

wallet, err := client.GetWalletBalance(map[string]interface{}{
	"accountType": "UNIFIED",
})
```

`SetLeverage(category, symbol, leverage, side)` validates that leverage is positive. Pass `nil` as `side` to set both buy and sell leverage, or a pointer to `"Buy"` / `"Sell"` to set one side.

## Pagination and time ranges

Some V5 list endpoints accept pagination cursors, `limit`, or time-range parameters. These fields are passed through untouched by the client. Preserve and pass the response cursor supplied by Bybit until the result set is exhausted; do not invent or reuse cursors across unrelated query shapes.

For historical data, use UTC timestamps and follow each endpoint's allowed range and maximum page size. Keep ingestion checkpoints in your own durable store rather than inferring them from the most recent in-memory response.

## Working with decoded data

JSON objects become `map[string]interface{}`, arrays become `[]interface{}`, and JSON numbers become `float64`. Check each assertion before using it in production code.

```go
result, ok := order["result"].(map[string]interface{})
if !ok {
	return fmt.Errorf("unexpected result payload")
}
orderID, _ := result["orderId"].(string)
```

See [Error Handling](Error-Handling.md) for complete response checks.

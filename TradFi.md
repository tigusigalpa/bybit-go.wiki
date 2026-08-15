`tradfi.go` adds helpers for traditional-finance instruments available through the V5 linear category. The helper methods use the same `*bybit.Client` as crypto methods; no separate constructor is required.

```go
client, err := bybit.NewClient(bybit.ClientConfig{
	APIKey:    os.Getenv("BYBIT_API_KEY"),
	APISecret: os.Getenv("BYBIT_API_SECRET"),
	Demo:      true,
})
```

> Instrument availability, contract specifications, leverage limits, market hours, and financing rules vary by account and region. Retrieve current instrument metadata from Bybit before trading.

## Terminology

- **Linear category**: the category used by these helpers when making V5 requests.
- **Symbol**: the exchange instrument identifier, such as `XAUUSD` or `US500USD`; it is not a human-readable asset name.
- **Position index**: the Bybit position-mode selector. `0` is commonly used for one-way mode; hedge-mode configuration may require a different value.
- **Reduce-only order**: an order intended to reduce an existing position, never increase it.
- **Swap / financing**: an instrument-specific charge or credit that may apply to positions held across a relevant session boundary.

## Instrument discovery

```go
all, err := client.GetTradFiInstruments("")
forex, err := client.GetTradFiInstruments(bybit.TradFiAssetForex)
metals, err := client.GetTradFiInstruments(bybit.TradFiAssetMetal)
```

Supported filter constants are `TradFiAssetForex`, `TradFiAssetMetal`, `TradFiAssetStock`, `TradFiAssetIndex`, and `TradFiAssetCommodity`. Filtering is heuristic and client-side, so use the raw instrument data as the source of truth.

Convenience symbol slices are available for browsing or examples:

- `TradFiMetals` — `XAUUSD`, `XAGUSD`, `XPTUSD`
- `TradFiForexMajors` and `TradFiForexMinors`
- `TradFiUSStocks` — includes `AAPLUSDT`, `GOOGLUSDT`, `NVDAUSDT`, and others
- `TradFiIndices` — includes `US30USD`, `US100USD`, `US500USD`, and others

`IsTradFiSymbol(symbol)` is also a convenience heuristic. It is not a substitute for requesting instrument metadata.

### Inspect instrument metadata

The raw response from `GetTradFiInstruments` contains the exchange-provided information that should drive validation. Before trading, locate the chosen symbol and inspect the fields relevant to tick size, quantity increments, leverage, market status, and trading constraints for your account.

```go
instruments, err := client.GetTradFiInstruments("")
if err != nil {
	log.Fatal(err)
}
// Validate the response and find the required symbol in result.list.
```

## Market data

```go
ticker, err := client.GetTradFiTicker("XAUUSD")
klines, err := client.GetTradFiKline("XAUUSD", "60", 100)
book, err := client.GetTradFiOrderbook("EURUSD", 25)
```

| Method | Purpose |
|---|---|
| `GetTradFiTicker(symbol)` | One ticker snapshot. |
| `GetTradFiTickers(symbols)` | One requested symbol, or all linear tickers when given zero/multiple symbols. |
| `GetMetalsTickers`, `GetForexTickers`, `GetStockTickers`, `GetIndexTickers` | Convenience methods that return linear ticker data. |
| `GetTradFiKline(symbol, interval, limit)` | OHLCV candles. |
| `GetTradFiOrderbook(symbol, depth)` | Order-book snapshot; depth `0` defaults to 25. |
| `GetTradFiSwapFee(symbol)` | Instrument response with financing-related fields when available. |

## Place and manage an order

```go
order, err := client.PlaceTradFiOrder(bybit.TradFiOrderParams{
	Symbol:      "XAUUSD",
	Side:        "Buy",
	OrderType:   "Limit",
	Qty:         "1",
	Price:       "2000",
	TimeInForce: "GTC",
	TakeProfit:  "2050",
	StopLoss:    "1975",
	OrderLinkID: "strategy-001",
})
```

`TradFiOrderParams` supports `Symbol`, `Side`, `OrderType`, `Qty`, `Price`, `TimeInForce`, `TakeProfit`, `StopLoss`, `PositionIdx`, `ReduceOnly`, and `OrderLinkID`. `TimeInForce` defaults to `GTC`; `Price` is included for limit orders when supplied.

Additional helpers:

```go
closed, err := client.CloseTradFiPosition("XAUUSD", "Buy", "1", 0)
leverage, err := client.SetTradFiLeverage("XAUUSD", 5)
orders, err := client.GetTradFiOpenOrders("XAUUSD")
positions, err := client.GetTradFiPositions("XAUUSD")
history, err := client.GetTradFiTradeHistory("XAUUSD", 50)
fees, err := client.GetTradFiFeeRate("XAUUSD")
```

`CloseTradFiPosition` creates a reduce-only market order in the opposite direction. Confirm the position mode and `positionIdx` for your account before calling it.

### Closing a position safely

```go
result, err := client.CloseTradFiPosition(
	"XAUUSD",
	"Buy", // current position side; the helper sends the opposite side
	"1",
	0,
)
```

Treat a successful submission as the start of reconciliation, not the final state. Read the returned `retCode`, then check positions, order status, and executions before updating your own ledger.

## Operational checks

Before submitting a real TradFi order:

1. Discover the instrument and validate it is available to the account.
2. Read lot-size, price-filter, leverage, and market-status fields from the instrument data.
3. Confirm position mode and available margin.
4. Use an idempotency-friendly `OrderLinkID` where appropriate.
5. Check the response's `retCode`, then reconcile with open orders/positions.

## Common pitfalls

| Pitfall | Safer approach |
|---|---|
| Treating a convenience symbol list as the live product catalog | Call `GetTradFiInstruments` and validate the selected instrument. |
| Assuming a stock-like symbol is available to every account | Check region, account eligibility, and instrument status first. |
| Sending a price or quantity with unsupported precision | Read the exchange filters and format the value accordingly. |
| Closing with the wrong side or position index | Reconcile the current position before submitting a reduce-only close. |
| Ignoring financing or market sessions | Review current instrument information and account statements. |

See [Error Handling](Error-Handling.md) for safe response validation.

# Advanced Usage

The `bybit-go` library offers several advanced features designed to simplify complex trading operations and provide greater flexibility. This section covers the universal order placement function and the built-in fee calculator.

## Universal Order Placement

The `PlaceOrder` function is a powerful, all-in-one method for placing spot, derivatives, and trigger orders. It abstracts away the complexities of different order types and provides a unified interface for all your trading needs.

### Spot Orders

To place a spot order, set the `Type` to `"spot"`.

```go
// Spot limit order
price := 30000.0
order, err := client.PlaceOrder(bybit.PlaceOrderParams{
    Type:      "spot",
    Symbol:    "BTCUSDT",
    Execution: "limit",
    Price:     &price,
    Side:      stringPtr("Buy"),
    Size:      0.01,
})
```

### Derivatives Orders

For derivatives, set the `Type` to `"derivatives"`. You can also specify leverage and TP/SL parameters.

```go
// Derivatives market order with leverage and TP/SL
leverage := 10.0
tpPercent := 0.02 // 2% take profit
slPercent := 0.01 // 1% stop loss

order, err := client.PlaceOrder(bybit.PlaceOrderParams{
    Type:      "derivatives",
    Symbol:    "BTCUSDT",
    Execution: "market",
    Side:      stringPtr("Buy"),
    Leverage:  &leverage,
    Size:      100.0, // Margin in USDT
    SlTp: &bybit.SlTpParams{
        Type:       "percent",
        TakeProfit: &tpPercent,
        StopLoss:   &slPercent,
    },
})
```

### Trigger Orders

To place a trigger order, set `Execution` to `"trigger"` and specify a `triggerPrice`.

```go
// Trigger order with absolute TP/SL
triggerPrice := 29500.0
tpAbsolute := 31000.0
slAbsolute := 29000.0

order, err := client.PlaceOrder(bybit.PlaceOrderParams{
    Type:      "derivatives",
    Symbol:    "BTCUSDT",
    Execution: "trigger",
    Price:     &triggerPrice,
    Side:      stringPtr("Buy"),
    Size:      150.0,
    SlTp: &bybit.SlTpParams{
        Type:       "absolute",
        TakeProfit: &tpAbsolute,
        StopLoss:   &slAbsolute,
    },
})
```

## Trading Fee Calculator

The `ComputeFee` function allows you to calculate trading fees for both spot and derivatives trades before placing an order. This is useful for accurately estimating your P&L.

### Spot Fee Calculation

```go
// Calculate the fee for a $1000 spot trade for a non-VIP user (taker)
feeSpot := client.ComputeFee("spot", 1000.0, "Non-VIP", "taker")
// Result: 1.0 USDT (0.1% fee)
```

### Derivatives Fee Calculation

For derivatives, the fee is calculated based on the position volume (margin * leverage).

```go
// Calculate the fee for a derivatives trade with $100 margin and 10x leverage for a VIP1 user (maker)
margin := 100.0
leverage := 10.0
volume := margin * leverage // 1000

feeDeriv := client.ComputeFee("derivatives", volume, "VIP1", "maker")
// Result: 0.4 USDT (0.04% fee)
```

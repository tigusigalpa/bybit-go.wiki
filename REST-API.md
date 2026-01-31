# REST API

The `bybit-go` library provides full coverage of the Bybit V5 REST API, allowing you to access market data, manage orders and positions, and interact with your account programmatically. All methods return a `map[string]interface{}` and an `error`.

## Market Data

Access real-time and historical market data for all available symbols and categories.

### Get Server Time

Fetches the current server time from Bybit. This is useful for synchronizing your local clock with the exchange's servers.

```go
serverTime, err := client.GetServerTime()
```

### Get Tickers

Retrieves real-time ticker information for a specific symbol or category.

```go
tickers, err := client.GetTickers(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
})
```

### Get Kline

Fetches historical kline (candlestick) data for a symbol.

```go
klines, err := client.GetKline(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
    "interval": "1",  // 1-minute interval
    "limit":    200,
})
```

### Get Orderbook

Retrieves the order book for a given symbol.

```go
orderbook, err := client.GetOrderbook(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
    "limit":    50,
})
```

### Get Recent Trades

Fetches the most recent public trades for a symbol.

```go
recentTrades, err := client.GetRecentTrades(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
    "limit":    50,
})
```

## Order Management

Create, amend, and cancel orders, as well as retrieve order history.

### Create Order

Places a new order on the exchange.

```go
order, err := client.CreateOrder(map[string]interface{}{
    "category":    "linear",
    "symbol":      "BTCUSDT",
    "side":        "Buy",
    "orderType":   "Limit",
    "qty":         "0.01",
    "price":       "30000",
    "timeInForce": "GTC",
})
```

### Get Open Orders

Retrieves all open orders for a given symbol or category.

```go
openOrders, err := client.GetOpenOrders(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
})
```

### Amend Order

Modifies an existing open order.

```go
amendedOrder, err := client.AmendOrder(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
    "orderId":  "your_order_id",
    "qty":      "0.02",
    "price":    "31000",
})
```

### Cancel Order

Cancels a single open order.

```go
cancelledOrder, err := client.CancelOrder(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
    "orderId":  "your_order_id",
})
```

### Cancel All Orders

Cancels all open orders for a given symbol or category.

```go
cancelledOrders, err := client.CancelAllOrders(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
})
```

### Get Order History

Retrieves the history of your orders.

```go
orderHistory, err := client.GetHistoryOrders(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
    "limit":    50,
})
```

## Position Management

Manage your trading positions, including leverage, TP/SL, and margin.

### Get Positions

Retrieves your current open positions.

```go
positions, err := client.GetPositions(map[string]interface{}{
    "category": "linear",
    "symbol":   "BTCUSDT",
})
```

### Set Leverage

Sets the leverage for a symbol.

```go
err := client.SetLeverage("linear", "BTCUSDT", 10.0, nil)
```

### Set Trading Stop (TP/SL)

Sets a take-profit and/or stop-loss for a position.

```go
err := client.SetTradingStop(map[string]interface{}{
    "category":    "linear",
    "symbol":      "BTCUSDT",
    "positionIdx": 0,
    "takeProfit":  "35000",
    "stopLoss":    "28000",
})
```

## Account & Wallet

Access your account information, wallet balances, and transaction history.

### Get Wallet Balance

Retrieves the balance of your wallet for a specific account type and coin.

```go
balance, err := client.GetWalletBalance(map[string]interface{}{
    "accountType": "UNIFIED",
    "coin":        "USDT",
})
```

### Get Transaction Log

Fetches your transaction history.

```go
transactions, err := client.GetTransactionLog(map[string]interface{}{
    "accountType": "UNIFIED",
    "category":    "linear",
    "limit":       50,
})
```

### Get Account Info

Retrieves general information about your account.

```go
accountInfo, err := client.GetAccountInfo()
```

# WebSocket API

The `bybit-go` library provides a powerful and easy-to-use WebSocket client for streaming real-time data from the Bybit exchange. This is essential for applications that require immediate market updates, such as algorithmic trading bots and live data dashboards.

## Creating a WebSocket Connection

To get started, create a new WebSocket connection using `bybit.NewWebSocket`. You can configure the connection for public or private streams, and for the mainnet or testnet.

```go
// Public WebSocket connection
wsPublic := bybit.NewWebSocket(bybit.WebSocketConfig{
    Testnet:   true,
    Region:    "global",
    IsPrivate: false,
})

// Private WebSocket connection
wsPrivate := bybit.NewWebSocket(bybit.WebSocketConfig{
    APIKey:    os.Getenv("BYBIT_API_KEY"),
    APISecret: os.Getenv("BYBIT_API_SECRET"),
    Testnet:   true,
    Region:    "global",
    IsPrivate: true,
})
```

## Subscribing to Streams

Once connected, you can subscribe to various data streams. The library provides convenient helper methods for common subscriptions.

### Public Streams

Public streams provide real-time market data and do not require authentication.

#### Subscribe to Order Book

```go
ws.SubscribeOrderbook("BTCUSDT", 50) // 50 levels of depth
```

#### Subscribe to Trades

```go
ws.SubscribeTrade("BTCUSDT")
```

#### Subscribe to Tickers

```go
ws.SubscribeTicker("BTCUSDT")
```

#### Subscribe to Klines

```go
ws.SubscribeKline("BTCUSDT", "1") // 1-minute klines
```

### Private Streams

Private streams provide real-time updates on your account, orders, and positions. These streams require API key authentication.

#### Subscribe to Positions

```go
ws.SubscribePosition()
```

#### Subscribe to Orders

```go
ws.SubscribeOrder()
```

#### Subscribe to Executions

```go
ws.SubscribeExecution()
```

#### Subscribe to Wallet

```go
ws.SubscribeWallet()
```

## Handling Messages

To process incoming WebSocket messages, you need to set a callback function using `ws.OnMessage`. This function will be called for every message received from the server.

```go
ws.OnMessage(func(data map[string]interface{}) {
    if topic, ok := data["topic"].(string); ok {
        fmt.Printf("Received update from topic %s: %v\n", topic, data["data"])
    }
})
```

## Listening for Messages

Finally, to start receiving messages, you must call `ws.Listen()`. This is a blocking call that will keep the connection alive and process incoming messages.

```go
fmt.Println("Connecting to WebSocket... Press Ctrl+C to exit.")
if err := ws.Listen(); err != nil {
    log.Fatal(err)
}
```

## Connection Management

The WebSocket client also includes methods for managing the connection:

*   `ws.Connect()`: Manually establishes a connection.
*   `ws.Close()`: Closes the WebSocket connection.
*   `ws.Ping()`: Sends a ping to the server to keep the connection alive.
*   `ws.IsConnected()`: Returns `true` if the client is connected.
*   `ws.GetSubscriptions()`: Returns a list of current subscriptions.

Create a WebSocket client with `NewWebSocket`. Connections are opened lazily when you subscribe, send a message, or call `Listen`.

```go
ws := bybit.NewWebSocket(bybit.WebSocketConfig{
	Demo: true,
})
defer ws.Close()
```

## Configuration

| Field | Description |
|---|---|
| `APIKey` / `APISecret` | Required for a private stream. |
| `Demo` | Uses the demo WebSocket endpoint. |
| `Region` | `global`, `nl`, `tr`, `kz`, `ge`, or `ae`; defaults to `global`. |
| `IsPrivate` | Selects the private endpoint and enables authentication when credentials are set. |

The public connection in this package targets the **spot** endpoint. Private connections target `/v5/private`.

## Connection flow

```text
NewWebSocket → Subscribe / Connect → (private: authenticate) → Listen
                                                           ↓
                                                callback for each message
                                                           ↓
                                            read error → callback error map
```

`Subscribe`, `Unsubscribe`, and `Ping` use `Send` internally. `Send` connects if the local client is not connected. This is convenient for simple programs, but production applications should centralize connection ownership so that shutdown and reconnection are deliberate.

## Public subscriptions

Register a callback before starting the listener:

```go
ws.OnMessage(func(message map[string]interface{}) {
	if topic, _ := message["topic"].(string); topic != "" {
		fmt.Println("received:", topic)
	}
})

if err := ws.SubscribeOrderbook("BTCUSDT", 50); err != nil {
	log.Fatal(err)
}
if err := ws.SubscribeTrade("BTCUSDT"); err != nil {
	log.Fatal(err)
}
if err := ws.SubscribeTicker("BTCUSDT"); err != nil {
	log.Fatal(err)
}

if err := ws.Listen(); err != nil {
	log.Fatal(err)
}
```

| Helper | Topic format |
|---|---|
| `SubscribeOrderbook(symbol, depth)` | `orderbook.{depth}.{symbol}` |
| `SubscribeTrade(symbol)` | `publicTrade.{symbol}` |
| `SubscribeTicker(symbol)` | `tickers.{symbol}` |
| `SubscribeKline(symbol, interval)` | `kline.{interval}.{symbol}` |
| `Subscribe(topics)` | Any supported topic strings. |

Use `Unsubscribe(topics)` to remove explicit topics. `GetSubscriptions()` returns a copy of the current subscription list.

## Private subscriptions

```go
ws := bybit.NewWebSocket(bybit.WebSocketConfig{
	APIKey:    os.Getenv("BYBIT_API_KEY"),
	APISecret: os.Getenv("BYBIT_API_SECRET"),
	Demo:      true,
	IsPrivate: true,
})
defer ws.Close()

if err := ws.SubscribePosition(); err != nil {
	log.Fatal(err)
}
if err := ws.SubscribeOrder(); err != nil {
	log.Fatal(err)
}
if err := ws.SubscribeExecution(); err != nil {
	log.Fatal(err)
}
if err := ws.SubscribeWallet(); err != nil {
	log.Fatal(err)
}
```

Authentication uses the API key, an expiry time, and an HMAC signature. Do not use a WebSocket client with missing credentials for private account topics.

## Message handling pattern

```go
ws.OnMessage(func(message map[string]interface{}) {
	if failed, _ := message["error"].(bool); failed {
		log.Printf("stream read failed: %v", message["message"])
		return
	}

	topic, _ := message["topic"].(string)
	switch topic {
	case "tickers.BTCUSDT":
		// Parse and publish the latest ticker snapshot.
	case "order":
		// Reconcile a private order update.
	}
})
```

Messages are decoded into maps, so validate the type of every nested field before using it. Avoid placing blocking I/O, network calls, or expensive calculations directly in the callback; publish the received event to a worker queue instead.

## Lifecycle and reconnects

`Listen` blocks while it reads messages. On a read error it invokes the callback with a map containing `error: true` and a textual `message`, then returns. The SDK does not reconnect automatically.

Your application should decide whether to retry, apply a backoff, create a fresh connection if needed, and resubscribe. Keep callbacks short; send heavier work to another goroutine or queue so the reader can continue processing messages.

Call `Ping()` to send a ping operation and `IsConnected()` to check the local connection state. Always call `Close()` during shutdown.

## Reconnect strategy

A robust application usually:

1. Detects the callback error event or a non-nil `Listen` return.
2. Stops or replaces the failed listener without racing the old connection.
3. Waits using bounded exponential backoff with jitter.
4. Creates/connects a WebSocket client and reapplies desired subscriptions.
5. Reconciles private order and position state through REST before relying on streaming updates again.

Keep a separate desired-topic set in your application. `GetSubscriptions` reports the SDK's local list, but the exchange connection may have dropped before a subscription was acknowledged.

## Troubleshooting

| Symptom | Check |
|---|---|
| Authentication does not succeed | Demo/production credentials, private endpoint configuration, key permissions, and system clock. |
| No public events | Topic spelling, product endpoint, symbol format, and whether the market is active. |
| Listener exits | Inspect the callback's `error` message; reconnect with backoff. |
| Missing account event | Reconcile using REST and verify that the private topic was subscribed successfully. |

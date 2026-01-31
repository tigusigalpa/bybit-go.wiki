# Quick Start

This guide will walk you through the process of making your first API call and subscribing to a real-time WebSocket stream using the `bybit-go` library. This should take you from zero to trading in just a few minutes.

## Example 1: Your First API Call

This example demonstrates how to initialize the client, verify the connection to the Bybit servers, get real-time market data, and place your first order.

```go
package main

import (
    "fmt"
    "log"
    "os"

    bybit "github.com/tigusigalpa/bybit-go"
)

func main() {
    // 1. Initialize the client
    client, err := bybit.NewClient(bybit.ClientConfig{
        APIKey:     os.Getenv("BYBIT_API_KEY"),
        APISecret:  os.Getenv("BYBIT_API_SECRET"),
        Testnet:    true, // Use the testnet for safe testing
        Region:     "global",
        Signature:  "hmac",
    })
    if err != nil {
        log.Fatal(err)
    }

    // 2. Verify the connection
    serverTime, err := client.GetServerTime()
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("✅ Connected! Server Time: %v\n", serverTime)

    // 3. Get real-time market data
    tickers, err := client.GetTickers(map[string]interface{}{
        "category": "linear",
        "symbol":   "BTCUSDT",
    })
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("📊 BTC/USDT Price: %v\n", tickers)

    // 4. Place your first order
    order, err := client.CreateOrder(map[string]interface{}{
        "category":    "linear",
        "symbol":      "BTCUSDT",
        "side":        "Buy",
        "orderType":   "Limit",
        "qty":         "0.01",
        "price":       "30000",
        "timeInForce": "GTC",
    })
    if err != nil {
        log.Fatal(err)
    }
    fmt.Printf("🎉 Order placed! ID: %v\n", order["result"].(map[string]interface{})["orderId"])
}
```

🎉 **Congratulations!** You have successfully made your first API call and placed an order.

## Example 2: Real-Time WebSocket Streaming

This example shows how to connect to the Bybit WebSocket server and subscribe to real-time market data streams. This is essential for building applications that react to market changes in real-time.

```go
package main

import (
    "fmt"
    "log"

    bybit "github.com/tigusigalpa/bybit-go"
)

func main() {
    // 1. Create a new WebSocket connection
    ws := bybit.NewWebSocket(bybit.WebSocketConfig{
        Testnet:   true,
        Region:    "global",
        IsPrivate: false, // Public stream
    })

    // 2. Subscribe to real-time data streams
    ws.SubscribeOrderbook("BTCUSDT", 50)
    ws.SubscribeTrade("BTCUSDT")
    ws.SubscribeTicker("BTCUSDT")

    // 3. Set a callback function to handle incoming messages
    ws.OnMessage(func(data map[string]interface{}) {
        if topic, ok := data["topic"].(string); ok {
            fmt.Printf("📨 Update from %s: %v\n", topic, data["data"])
        }
    })

    // 4. Start listening for messages
    fmt.Println("🎬 WebSocket streaming started! Press Ctrl+C to stop...")
    if err := ws.Listen(); err != nil {
        log.Fatal(err)
    }
}
```

⚡ With just a few lines of code, you are now streaming real-time market data!

## Next Steps

Now that you have a basic understanding of how to use the library, you can explore the more advanced features:

*   **[REST API](https://github.com/tigusigalpa/bybit-go/wiki/REST-API)**: Dive deeper into the available REST API methods.
*   **[WebSocket API](https://github.com/tigusigalpa/bybit-go/wiki/WebSocket-API)**: Learn more about public and private WebSocket streams.
*   **[Advanced Usage](https://github.com/tigusigalpa/bybit-go/wiki/Advanced-Usage)**: Discover powerful features like the universal order placement function.

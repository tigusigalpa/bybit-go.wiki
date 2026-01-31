# Examples

The `bybit-go` repository includes a comprehensive set of examples in the `examples/` directory. These examples are designed to help you understand the various features of the library and provide a starting point for your own applications.

## How to Run the Examples

1.  **Navigate to the examples directory**:

    ```shell
    cd examples
    ```

2.  **Set your API credentials**:

    Most examples require API credentials. You can set them as environment variables:

    ```shell
    export BYBIT_API_KEY="your_api_key"
    export BYBIT_API_SECRET="your_api_secret"
    ```

3.  **Run an example**:

    Use `go run` to execute any of the example files.

    ```shell
    go run basic_client.go
    ```

## Available Examples

The following table provides an overview of the available examples and their purpose.

| Example File | Description | Difficulty |
| --- | --- | --- |
| `basic_client.go` | Demonstrates client initialization and basic API calls. | ⭐ Beginner |
| `market_data.go` | Shows how to fetch real-time market data. | ⭐ Beginner |
| `advanced_market_data.go` | Covers more advanced market data endpoints like open interest and funding rates. | ⭐⭐ Intermediate |
| `order_management.go` | Provides examples of placing, amending, and canceling orders. | ⭐⭐ Intermediate |
| `position_management.go` | Demonstrates how to manage positions, including leverage and TP/SL. | ⭐⭐ Intermediate |
| `account_info.go` | Shows how to retrieve account information, balances, and transaction history. | ⭐⭐ Intermediate |
| `demo_trading.go` | Provides an example of using the demo trading client. | ⭐ Beginner |
| `websocket_public.go` | Demonstrates how to subscribe to public WebSocket streams. | ⭐⭐ Intermediate |
| `websocket_private.go` | Shows how to subscribe to private, authenticated WebSocket streams. | ⭐⭐⭐ Advanced |

_For a detailed list of all supported regional endpoints, please see the [Regional Endpoints](https://github.com/tigusigalpa/bybit-go/wiki/Regional-Endpoints) page._

# Configuration

The `bybit-go` client can be configured either programmatically or through environment variables. This flexibility allows you to manage your API credentials and settings securely in different environments.

## Programmatic Configuration

You can configure the client by passing a `bybit.ClientConfig` struct to the `bybit.NewClient` function. This is the most flexible method and allows for detailed customization.

```go
package main

import (
    "log"
    "os"

    bybit "github.com/tigusigalpa/bybit-go"
)

func main() {
    client, err := bybit.NewClient(bybit.ClientConfig{
        APIKey:     os.Getenv("BYBIT_API_KEY"),
        APISecret:  os.Getenv("BYBIT_API_SECRET"),
        Testnet:    true,                // Use the testnet environment
        Region:     "global",            // Set the API endpoint region
        RecvWindow: 5000,                // Request receive window (in milliseconds)
        Signature:  "hmac",              // Signature type: "hmac" or "rsa"
    })
    if err != nil {
        log.Fatal(err)
    }

    // ... use the client
}
```

## Configuration via Environment Variables

For a quicker setup, especially in development environments, you can configure the client using environment variables. The library will automatically read these variables if they are present.

```shell
export BYBIT_API_KEY="your_api_key"
export BYBIT_API_SECRET="your_api_secret"
export BYBIT_TESTNET="true"
export BYBIT_REGION="global"
```

> **💡 Pro Tip:** Use a `.env` file for local development to manage your environment variables easily.

## Configuration Reference

The following table provides a complete reference for all configuration parameters available in the `bybit.ClientConfig` struct.

| Parameter | Type | Default | Description | Example |
| --- | --- | --- | --- | --- |
| `APIKey` | `string` | **Required** | Your Bybit API public key. | `"abc123..."` |
| `APISecret` | `string` | **Required** | Your Bybit API secret key. | `"xyz789..."` |
| `Testnet` | `bool` | `false` | If `true`, the client will use the testnet environment. | `true` |
| `Region` | `string` | `"global"` | The regional API endpoint to use. See [Regional Endpoints](https://github.com/tigusigalpa/bybit-go/wiki/Regional-Endpoints) for options. | `"nl"`, `"tr"`, `"kz"` |
| `RecvWindow` | `int` | `5000` | The time in milliseconds that a request is valid for. | `10000` |
| `Signature` | `string` | `"hmac"` | The signature algorithm to use. Can be `"hmac"` or `"rsa"`. | `"rsa"` |
| `RSAPrivateKey` | `string` | `""` | Your RSA private key in PEM format. Required if `Signature` is set to `"rsa"`. | `"-----BEGIN...` |
| `HTTPClient` | `*http.Client` | `&http.Client{Timeout: 30 * time.Second}` | An optional custom HTTP client. | `&http.Client{...}` |

## Next Steps

With the client configured, you are now ready to start making API calls. Head over to the **[Quick Start](https://github.com/tigusigalpa/bybit-go/wiki/Quick-Start)** guide for a hands-on example.

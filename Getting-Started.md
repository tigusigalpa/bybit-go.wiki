## Requirements

- Go 1.21 or newer;
- a Bybit API key and secret only for signed endpoints;
- demo credentials when using the demo environment.

Install the module:

```bash
go get github.com/tigusigalpa/bybit-go
```

```go
import bybit "github.com/tigusigalpa/bybit-go"
```

## Create a client

Public market-data requests do not need credentials:

```go
client, err := bybit.NewClient(bybit.ClientConfig{Demo: true})
if err != nil {
	log.Fatal(err)
}
```

Use environment variables for credentials. Do not place them in source code, logs, examples, or commits.

```go
client, err := bybit.NewClient(bybit.ClientConfig{
	APIKey:    os.Getenv("BYBIT_API_KEY"),
	APISecret: os.Getenv("BYBIT_API_SECRET"),
	Demo:      true,
})
```

## Configuration reference

| Field | Default | Notes |
|---|---:|---|
| `APIKey` | — | API key used for signed REST requests. |
| `APISecret` | — | Secret used with HMAC signing. |
| `Demo` | `false` | Uses `https://api-demo.bybit.com`. |
| `Region` | `global` | `global`, `nl`, `tr`, `kz`, `ge`, `ae`, or `demo`. |
| `RecvWindow` | `5000` | Receive window in milliseconds. |
| `Signature` | `hmac` | `hmac` or `rsa`. |
| `RSAPrivateKey` | — | PEM private key required by `rsa`. |
| `HTTPClient` | 30-second timeout | Optional `*http.Client` for custom transport/timeout behavior. |

`Demo: true` takes priority over `Region`. The API client normalizes the signature name and rejects unsupported signature types during construction.

## First request

```go
serverTime, err := client.GetServerTime()
if err != nil {
	log.Fatal(err)
}

fmt.Println(serverTime["time"])
```

Then fetch a ticker:

```go
tickers, err := client.GetTickers(map[string]interface{}{
	"category": "linear",
	"symbol":   "BTCUSDT",
})
if err != nil {
	log.Fatal(err)
}
fmt.Printf("%+v\n", tickers["result"])
```

## Authentication model

The REST client includes Bybit authentication headers on requests. When `Signature` is `hmac` (the default), it signs data using HMAC-SHA256 and `APISecret`. When `Signature` is `rsa`, it signs with the supplied PEM RSA private key.

Public endpoints can be called without credentials. Private endpoints require a valid API key with the corresponding permissions. An HTTP response can still contain a Bybit rejection, so check `retCode` after every call; see [Error Handling](Error-Handling.md).

## Configuration recipes

### Production client with a custom timeout

```go
transport := &http.Client{Timeout: 15 * time.Second}
client, err := bybit.NewClient(bybit.ClientConfig{
	APIKey:     os.Getenv("BYBIT_API_KEY"),
	APISecret:  os.Getenv("BYBIT_API_SECRET"),
	Region:     "global",
	HTTPClient: transport,
})
```

### RSA client

```go
pemKey, err := os.ReadFile(os.Getenv("BYBIT_RSA_PRIVATE_KEY_FILE"))
if err != nil {
	log.Fatal(err)
}

client, err := bybit.NewClient(bybit.ClientConfig{
	APIKey:        os.Getenv("BYBIT_API_KEY"),
	Signature:     "rsa",
	RSAPrivateKey: string(pemKey),
})
```

The private key must be a PKCS#1 or PKCS#8 RSA private key in PEM form. Do not use a public key and do not load the private key into browser-delivered code.

## Regional endpoints

`Client.BaseURI()` returns the active REST base URL. The package maps regions as follows:

| Region | REST endpoint |
|---|---|
| `global` | `https://api.bybit.com` |
| `nl` | `https://api.bybit.nl` |
| `tr` | `https://api.bybit-tr.com` |
| `kz` | `https://api.bybit.kz` |
| `ge` | `https://api.bybitgeorgia.ge` |
| `ae` | `https://api.bybit.ae` |
| `demo` or `Demo: true` | `https://api-demo.bybit.com` |

Availability depends on your jurisdiction and account. Confirm the endpoint and product support in the official Bybit documentation before going live.

## Startup checklist

Before deploying a service, confirm that:

1. The service receives credentials from a secure source.
2. The selected region and environment are correct.
3. The HTTP timeout suits the application's latency budget.
4. The account has only the necessary API permissions.
5. The application checks both Go errors and Bybit `retCode` values.
6. A failed order can be reconciled using order history or a client-supplied order link ID.

Next: [REST API](REST-API.md) and [Error Handling](Error-Handling.md).

The SDK separates HTTP/transport failures from Bybit business-level failures. Handle both before considering a request successful.

## 1. Go errors

The `error` return value covers:

- request creation and network failures;
- RSA-signing failures;
- non-2xx HTTP responses;
- invalid JSON in a successful HTTP response.

Non-2xx responses return `*bybit.HTTPError` with `StatusCode`, `Status`, and `Body`.

```go
response, err := client.CreateOrder(params)
if err != nil {
	var httpErr *bybit.HTTPError
	if errors.As(err, &httpErr) {
		log.Printf("HTTP status: %d; body: %s", httpErr.StatusCode, httpErr.Body)
	}
	return err
}
```

## 2. Bybit API errors

Bybit commonly sends an HTTP 200 response even if the operation is rejected. Check `retCode` and `retMsg` in every response.

```go
func requireSuccess(response map[string]interface{}) error {
	code, ok := response["retCode"].(float64)
	if !ok {
		return fmt.Errorf("Bybit response has no numeric retCode")
	}
	if code != 0 {
		return fmt.Errorf("Bybit API error %v: %v", code, response["retMsg"])
	}
	return nil
}

response, err := client.GetTickers(params)
if err != nil {
	return err
}
if err := requireSuccess(response); err != nil {
	return err
}
```

## Rate limits and retries

The package does not retry requests automatically. Retrying a safe market-data request can be appropriate after a rate-limit or temporary server error; retrying an order request blindly can create duplicate orders.

For order workflows, use a unique `orderLinkId` where the Bybit API supports it, record the operation locally, and reconcile the result with order history before retrying. Respect exchange-provided rate-limit guidance.

### Retry decision guide

| Situation | Typical response |
|---|---|
| Network timeout before receiving a response | Do not assume an order failed. Reconcile by `orderLinkId` or order history before retrying. |
| HTTP 429 | Back off according to exchange guidance; reduce request concurrency. |
| HTTP 5xx | Retry idempotent reads with bounded exponential backoff. Reconcile writes before retrying. |
| `retCode != 0` | Inspect `retMsg` and endpoint rules; fix the request rather than repeatedly retrying it. |
| JSON/type mismatch | Log redacted context, alert if persistent, and avoid making a trading decision from incomplete data. |

The SDK intentionally does not implement a universal retry policy because the safe choice depends on the operation and your order-idempotency strategy.

## Parsing response data safely

Avoid chained type assertions on a response received over the network:

```go
result, ok := response["result"].(map[string]interface{})
if !ok {
	return fmt.Errorf("missing result object")
}
list, ok := result["list"].([]interface{})
if !ok || len(list) == 0 {
	return fmt.Errorf("empty result list")
}
ticker, ok := list[0].(map[string]interface{})
if !ok {
	return fmt.Errorf("unexpected ticker")
}
lastPrice, _ := ticker["lastPrice"].(string)
```

This is especially important for optional fields that vary by category or account mode.

## Error boundaries in a service

For a production integration, keep these concerns separate:

```text
HTTP/WebSocket adapter → response validation → domain decision → persistence/execution
```

The adapter should translate `HTTPError`, network errors, and `retCode` failures into a small set of application errors. Domain logic should receive validated prices, balances, and order states rather than raw maps wherever practical. This makes upgrades to exchange payloads easier to test.

## Incident checklist

When an order or account call behaves unexpectedly, capture the following without exposing secrets:

1. Timestamp, endpoint, and environment (demo or production).
2. Public request fields such as category, symbol, quantity, and order link ID.
3. HTTP status and sanitized body, or Go transport error.
4. Bybit `retCode`, `retMsg`, and any request identifiers in the response.
5. The result of a follow-up order/position/history reconciliation.

## Logging safely

Do not log API secrets, private keys, or complete signed headers. When logging a failed request, capture a request ID, endpoint, public parameters, status, and Bybit `retCode`/`retMsg`; redact credentials and any sensitive account details.

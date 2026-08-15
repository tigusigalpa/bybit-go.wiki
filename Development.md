## Repository layout

| Path | Purpose |
|---|---|
| `client.go` | Core REST client, authentication, market/order/account/position helpers. |
| `websocket.go` | WebSocket connection, authentication, subscriptions, listener, and lifecycle helpers. |
| `demo.go` | `DemoClient` and demo-specific operations. |
| `tradfi.go` | TradFi instrument lists and helpers. |
| `examples/` | Standalone example programs. |
| `wiki/` | Markdown pages ready to publish to the GitHub Wiki. |

## Run the checks

```bash
go test ./...
go vet ./...
```

Format modified Go files before submitting a change:

```bash
gofmt -w path/to/changed_file.go
```

The GitHub Actions workflow runs module consistency checks, `go test -race ./...`, and `go vet ./...` against Go 1.21 and the current stable Go release.

## Testing approach

The unit suite avoids requiring live credentials or exchange access. It checks client defaults and validation, request signing/query construction, HTTP and JSON failures, TradFi filtering, and WebSocket URL/subscription helpers.

When adding behavior, prefer deterministic tests with a custom `http.RoundTripper` or a local test server. Tests should verify the request method, path, query, body, headers, and returned error contract without hitting the live API.

```go
client, err := bybit.NewClient(bybit.ClientConfig{
	HTTPClient: &http.Client{Transport: roundTripFunc(func(req *http.Request) (*http.Response, error) {
		// Assert request details and return a controlled response.
	})},
})
```

Keep network-dependent examples outside unit tests. A test suite that needs a funded account or an active market is not suitable for the repository CI pipeline.

## Examples

Examples are independent programs. From the repository root, run one with:

```bash
go run examples/basic_client/main.go
```

Read [examples/README.md](../examples/README.md) before running order-management or private WebSocket examples. They may need credentials and can access the network.

## Documentation guidelines

- Keep Wiki pages in `wiki/` in English and link related pages using relative Markdown links.
- Use generic environment-variable names in code examples.
- Explain when a field is passed through to Bybit rather than validated by this SDK.
- Avoid presenting instrument lists, fee rates, market hours, or endpoint rules as permanent facts; link to the authoritative Bybit reference where values can change.
- Update README and Wiki links when adding or renaming a page.

## Contributing

1. Keep the public API and existing users in mind.
2. Add or update a unit test for any behavior change.
3. Avoid logging or committing credentials, private keys, account IDs, or personal information.
4. Keep documentation examples safe: use environment variables and demo mode where possible.
5. Run formatting, tests, and vet locally before opening a pull request.

When adding an endpoint wrapper, preserve the V5 parameter names and link to the appropriate official Bybit API page. The client intentionally uses maps, so a focused helper should not prevent callers from using new optional API fields.

## Release checklist

1. Run `gofmt`, `go test ./...`, and `go vet ./...`.
2. Confirm CI is green on supported Go versions.
3. Review public API and error-contract changes for compatibility impact.
4. Update README, Wiki pages, and release notes with user-visible behavior.
5. Tag the release and publish a concise GitHub release summary.

## Publishing these Wiki pages

The files in `wiki/` are Markdown source files. To publish them to GitHub's repository Wiki, copy each file into the Wiki repository using the same filename, or configure your documentation workflow to synchronize this directory. `Home.md` is the Wiki landing page.

# Regional Endpoints

The `bybit-go` library supports multiple regional endpoints to provide lower latency for users around the world. You can specify the desired region in the client configuration.

## REST API Endpoints

The following table lists the available regional endpoints for the REST API.

| Region | Code | Endpoint |
| --- | --- | --- |
| 🌐 Global | `global` | `https://api.bybit.com` |
| 🇳🇱 Netherlands | `nl` | `https://api.bybit.nl` |
| 🇹🇷 Turkey | `tr` | `https://api.bybit-tr.com` |
| 🇰🇿 Kazakhstan | `kz` | `https://api.bybit.kz` |
| 🇬🇪 Georgia | `ge` | `https://api.bybitgeorgia.ge` |
| 🇦🇪 UAE | `ae` | `https://api.bybit.ae` |
| 🧪 Testnet | `testnet` | `https://api-testnet.bybit.com` |

## WebSocket Endpoints

The WebSocket endpoints also vary by region and whether you are connecting to a public or private stream.

| Region | Stream Type | Endpoint |
| --- | --- | --- |
| 🌐 Global | Public | `wss://stream.bybit.com/v5/public/spot` |
| 🌐 Global | Private | `wss://stream.bybit.com/v5/private` |
| 🇳🇱 Netherlands | Public | `wss://stream.bybit.nl/v5/public/spot` |
| 🇳🇱 Netherlands | Private | `wss://stream.bybit.nl/v5/private` |
| 🇹🇷 Turkey | Public | `wss://stream.bybit-tr.com/v5/public/spot` |
| 🇹🇷 Turkey | Private | `wss://stream.bybit-tr.com/v5/private` |
| 🧪 Testnet | Public | `wss://stream-testnet.bybit.com/v5/public/spot` |
| 🧪 Testnet | Private | `wss://stream-testnet.bybit.com/v5/private` |

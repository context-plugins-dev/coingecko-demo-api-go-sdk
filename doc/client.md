
# Client Class Documentation

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpConfiguration | [`HttpConfiguration`](../doc/http-configuration.md) | Configurable http client options like timeout and retries. |
| loggerConfiguration | [`LoggerConfiguration`](../doc/logger-configuration.md) | Represents the logger configurations for API calls |
| headerAuthCredentials | [`HeaderAuthCredentials`](auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| queryAuthCredentials | [`QueryAuthCredentials`](auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

The API client can be initialized as follows:

```go
package main

import (
    "coinGeckoDemoApi"
)

func main() {
    client := coinGeckoDemoApi.NewClient(
    coinGeckoDemoApi.CreateConfiguration(
            coinGeckoDemoApi.WithHttpConfiguration(
                coinGeckoDemoApi.CreateHttpConfiguration(
                    coinGeckoDemoApi.WithTimeout(30),
                ),
            ),
            coinGeckoDemoApi.WithHeaderAuthCredentials(
                coinGeckoDemoApi.NewHeaderAuthCredentials("x-cg-demo-api-key"),
            ),
            coinGeckoDemoApi.WithQueryAuthCredentials(
                coinGeckoDemoApi.NewQueryAuthCredentials("x_cg_demo_api_key"),
            ),
            coinGeckoDemoApi.WithLoggerConfiguration(
                coinGeckoDemoApi.WithLevel("info"),
                coinGeckoDemoApi.WithRequestConfiguration(
                    coinGeckoDemoApi.WithRequestBody(true),
                ),
                coinGeckoDemoApi.WithResponseConfiguration(
                    coinGeckoDemoApi.WithResponseHeaders(true),
                ),
            ),
        ),
    )
}
```

## CoinGecko Demo API Client

The gateway for the SDK. This class acts as a factory for the Apis and also holds the configuration of the SDK.

## Apis

| Name | Description |
|  --- | --- |
| Api() | Gets Api |


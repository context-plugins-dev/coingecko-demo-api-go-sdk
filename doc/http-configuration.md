
# HttpConfiguration

The following parameters are configurable for the HttpConfiguration:

## Properties

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| timeout | `float64` | Timeout in seconds.<br>*Default*: `30` | `WithTimeout` | `Timeout()` |
| transport | `httpRoundTripper` | Establishes network connection and caches them for reuse.<br>*Default*: `http.DefaultTransport` | `WithTransport` | `Transport()` |
| retryConfiguration | [`coinGeckoDemoApiRetryConfiguration`](../doc/retry-configuration.md) | Configurations to retry requests.<br>*Default*: `coinGeckoDemoApi.DefaultRetryConfiguration()` | `WithRetryConfiguration` | `RetryConfiguration()` |

The httpConfiguration can be initialized as follows:

```go
package main

import (
    "coinGeckoDemoApi"
    "net/http"
)

func main() {
    httpConfiguration := coinGeckoDemoApi.CreateHttpConfiguration(
        coinGeckoDemoApi.WithTimeout(30),
        coinGeckoDemoApi.WithTransport(http.DefaultTransport),
        coinGeckoDemoApi.WithRetryConfiguration(coinGeckoDemoApi.DefaultRetryConfiguration()),
    )
}
```


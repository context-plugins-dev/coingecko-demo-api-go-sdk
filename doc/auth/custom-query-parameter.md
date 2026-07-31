
# Custom Query Parameter



Documentation for accessing and setting credentials for queryAuth.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| xCgDemoApiKey | `string` | Learn how to [set up your API key](https://docs.coingecko.com/docs/setting-up-your-api-key) | `WithXCgDemoApiKey` | `XCgDemoApiKey()` |



**Note:** Required auth credentials can be set using `WithQueryAuthCredentials()` by providing a credentials instance with `NewQueryAuthCredentials()` in the configuration initialization and accessed using the `QueryAuthCredentials()` method in the configuration instance.

## Usage Example

### Client Initialization

You must provide credentials in the client as shown in the following code snippet.

```go
package main

import (
    "coinGeckoDemoApi"
)

func main() {
    client := coinGeckoDemoApi.NewClient(
    coinGeckoDemoApi.CreateConfiguration(
            coinGeckoDemoApi.WithQueryAuthCredentials(
                coinGeckoDemoApi.NewQueryAuthCredentials("x_cg_demo_api_key"),
            ),
        ),
    )
}
```



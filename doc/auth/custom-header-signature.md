
# Custom Header Signature



Documentation for accessing and setting credentials for headerAuth.

## Auth Credentials

| Name | Type | Description | Setter | Getter |
|  --- | --- | --- | --- | --- |
| xCgDemoApiKey | `string` | Learn how to [set up your API key](https://docs.coingecko.com/docs/setting-up-your-api-key) | `WithXCgDemoApiKey` | `XCgDemoApiKey()` |



**Note:** Required auth credentials can be set using `WithHeaderAuthCredentials()` by providing a credentials instance with `NewHeaderAuthCredentials()` in the configuration initialization and accessed using the `HeaderAuthCredentials()` method in the configuration instance.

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
            coinGeckoDemoApi.WithHeaderAuthCredentials(
                coinGeckoDemoApi.NewHeaderAuthCredentials("x-cg-demo-api-key"),
            ),
        ),
    )
}
```



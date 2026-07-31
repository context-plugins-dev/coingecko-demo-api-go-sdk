
# Getting Started with CoinGecko Demo API

## Introduction

### Requirements

The SDK requires **Go version 1.18 or above**.

## Building

### Install Dependencies

Resolve all the SDK dependencies, using the `go get` command.

## Installation

The following section explains how to use the coinGeckoDemoApi library in a new project.

### 1. Add SDK as a Dependency to the Application

- Add the following lines to your application's `go.mod` file:

```go
replace coinGeckoDemoApi => ".\\coingecko-demo-api-go_generic_lib" // local path to the SDK

require coinGeckoDemoApi v0.0.0
```

- Resolve the dependencies in the updated `go.mod` file, using the `go get` command.

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| httpConfiguration | [`HttpConfiguration`](doc/http-configuration.md) | Configurable http client options like timeout and retries. |
| loggerConfiguration | [`LoggerConfiguration`](doc/logger-configuration.md) | Represents the logger configurations for API calls |
| headerAuthCredentials | [`HeaderAuthCredentials`](doc/auth/custom-header-signature.md) | The Credentials Setter for Custom Header Signature |
| queryAuthCredentials | [`QueryAuthCredentials`](doc/auth/custom-query-parameter.md) | The Credentials Setter for Custom Query Parameter |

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

## Authorization

This API uses the following authentication schemes.

* [`headerAuth (Custom Header Signature)`](doc/auth/custom-header-signature.md)
* [`queryAuth (Custom Query Parameter)`](doc/auth/custom-query-parameter.md)

## List of APIs

* [API](doc/controllers/api.md)

## SDK Infrastructure

### Configuration

* [HttpConfiguration](doc/http-configuration.md)
* [LoggerConfiguration](doc/logger-configuration.md)
* [RequestLoggerConfiguration](doc/request-logger-configuration.md)
* [ResponseLoggerConfiguration](doc/response-logger-configuration.md)
* [RetryConfiguration](doc/retry-configuration.md)

### Utilities

* [ApiResponse](doc/api-response.md)


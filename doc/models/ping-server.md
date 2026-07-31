
# Ping Server

*This model accepts additional fields of type interface{}.*

## Structure

`PingServer`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GeckoSays` | `string` | Required | API server status message |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    pingServer := models.PingServer{
        GeckoSays:            "gecko_says6",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


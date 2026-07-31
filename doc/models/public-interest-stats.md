
# Public Interest Stats

Public interest statistics

*This model accepts additional fields of type interface{}.*

## Structure

`PublicInterestStats`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AlexaRank` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Alexa rank |
| `BingMatches` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Bing search matches |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    publicInterestStats := models.PublicInterestStats{
        AlexaRank:            models.NewOptional(models.ToPointer(float64(182.32))),
        BingMatches:          models.NewOptional(models.ToPointer(float64(160.54))),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


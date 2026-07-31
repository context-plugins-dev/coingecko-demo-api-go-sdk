
# Included 3

*This model accepts additional fields of type interface{}.*

## Structure

`Included3`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `*string` | Optional | - |
| `Type` | `*string` | Optional | - |
| `Attributes` | [`*models.Attributes8`](../../doc/models/attributes-8.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    included3 := models.Included3{
        Id:                   models.ToPointer("id8"),
        Type:                 models.ToPointer("type8"),
        Attributes:           models.ToPointer(models.Attributes8{
            BaseTokenAddress:                models.ToPointer("base_token_address4"),
            QuoteTokenAddress:               models.ToPointer("quote_token_address0"),
            QuoteTokenAddresses:             []string{
                "quote_token_addresses1",
                "quote_token_addresses2",
                "quote_token_addresses3",
            },
            SentimentVotePositivePercentage: models.ToPointer(float64(60.36)),
            SentimentVoteNegativePercentage: models.ToPointer(float64(189.9)),
            AdditionalProperties:            map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        }),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


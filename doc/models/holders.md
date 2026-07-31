
# Holders

Token holder information

*This model accepts additional fields of type interface{}.*

## Structure

`Holders`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Count` | `*int` | Optional | Number of holders |
| `DistributionPercentage` | `map[string]string` | Optional | Holder distribution percentage (keys vary by chain, e.g. top_10, 11_30, 31_50, rest) |
| `LastUpdated` | `*string` | Optional | Last updated timestamp |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    holders := models.Holders{
        Count:                  models.ToPointer(46),
        DistributionPercentage: map[string]string{
            "key0": "distribution_percentage0",
            "key1": "distribution_percentage1",
        },
        LastUpdated:            models.ToPointer("last_updated8"),
        AdditionalProperties:   map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


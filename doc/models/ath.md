
# Ath

NFT collection all time highs

*This model accepts additional fields of type interface{}.*

## Structure

`Ath`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `NativeCurrency` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Usd` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    ath := models.Ath{
        NativeCurrency:       models.ToPointer(float64(47.88)),
        Usd:                  models.ToPointer(float64(129.68)),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


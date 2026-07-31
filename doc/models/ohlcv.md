
# Ohlcv

*This model accepts additional fields of type interface{}.*

## Structure

`Ohlcv`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Data` | [`models.Data9`](../../doc/models/data-9.md) | Required | - |
| `Meta` | [`models.Meta`](../../doc/models/meta.md) | Required | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    ohlcv := models.Ohlcv{
        Data:                 models.Data9{
            Id:                   "id0",
            Type:                 "type0",
            Attributes:           models.Attributes4{
                OhlcvList:            [][]float64{
                    {
                        float64(68.6),
                    },
                },
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        Meta:                 models.Meta{
            Base:                 models.ToPointer(models.Base{
                Name:                 models.ToPointer("name6"),
                Symbol:               models.ToPointer("symbol2"),
                CoingeckoCoinId:      models.NewOptional(models.ToPointer("coingecko_coin_id2")),
                Address:              models.ToPointer("address2"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            }),
            Quote:                models.ToPointer(models.Quote{
                Name:                 models.ToPointer("name0"),
                Symbol:               models.ToPointer("symbol2"),
                CoingeckoCoinId:      models.NewOptional(models.ToPointer("coingecko_coin_id8")),
                Address:              models.ToPointer("address6"),
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            }),
            AdditionalProperties: map[string]interface{}{
                "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
            },
        },
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


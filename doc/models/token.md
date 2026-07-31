
# Token

*This model accepts additional fields of type interface{}.*

## Structure

`Token`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ChainId` | [`float64`](../../doc/models/precision.md) | Required | Chainlist's chain ID |
| `Address` | `string` | Required | Token contract address |
| `Name` | `string` | Required | Token name |
| `Symbol` | `string` | Required | Token symbol |
| `Decimals` | [`float64`](../../doc/models/precision.md) | Required | Token decimals |
| `LogoUri` | `string` | Required | Token image URL |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    token := models.Token{
        ChainId:              float64(158.7),
        Address:              "address2",
        Name:                 "name6",
        Symbol:               "symbol8",
        Decimals:             float64(50.7),
        LogoUri:              "logoURI4",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


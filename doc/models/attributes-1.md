
# Attributes 1

*This model accepts additional fields of type interface{}.*

## Structure

`Attributes1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Address` | `*string` | Optional | - |
| `Name` | `*string` | Optional | - |
| `Symbol` | `*string` | Optional | - |
| `Decimals` | `*int` | Optional | - |
| `ImageUrl` | `*string` | Optional | - |
| `CoingeckoCoinId` | `*string` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    attributes1 := models.Attributes1{
        Address:              models.ToPointer("address4"),
        Name:                 models.ToPointer("name8"),
        Symbol:               models.ToPointer("symbol0"),
        Decimals:             models.ToPointer(124),
        ImageUrl:             models.ToPointer("image_url4"),
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


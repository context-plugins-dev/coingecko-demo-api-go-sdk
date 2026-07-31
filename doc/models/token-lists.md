
# Token Lists

*This model accepts additional fields of type interface{}.*

## Structure

`TokenLists`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Name` | `string` | Required | Token list name |
| `LogoUri` | `string` | Required | Token list logo URL |
| `Keywords` | `[]string` | Required | Token list keywords |
| `Timestamp` | `time.Time` | Required | Token list generation timestamp |
| `Tokens` | [`[]models.Token`](../../doc/models/token.md) | Required | List of tokens |
| `Version` | [`models.Version`](../../doc/models/version.md) | Required | Token list version |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "log"
    "time"
    "coinGeckoDemoApi/models"
)

func main() {
    parseTime := func(layout, value string, errCallback func(error)) time.Time {
        dateTime, err := time.Parse(layout, value)
        if err != nil {
            errCallback(err) 
       }
        return dateTime
    }
    tokenLists := models.TokenLists{
        Name:                 "name2",
        LogoUri:              "logoURI0",
        Keywords:             []string{
            "keywords9",
            "keywords8",
        },
        Timestamp:            parseTime(time.RFC3339, "2016-03-13T12:52:32.123Z", func(err error) { log.Fatalln(err) }),
        Tokens:               []models.Token{
            models.Token{
                ChainId:              float64(120.68),
                Address:              "address4",
                Name:                 "name8",
                Symbol:               "symbol0",
                Decimals:             float64(27.32),
                LogoUri:              "logoURI6",
                AdditionalProperties: map[string]interface{}{
                    "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
                },
            },
        },
        Version:              models.Version{
            Major:                models.ToPointer(float64(131.98)),
            Minor:                models.ToPointer(float64(74.22)),
            Patch:                models.ToPointer(float64(252.26)),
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


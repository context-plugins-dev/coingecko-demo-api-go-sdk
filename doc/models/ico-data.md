
# Ico Data

ICO data

*This model accepts additional fields of type interface{}.*

## Structure

`IcoData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IcoStartDate` | `*string` | Optional | ICO start date |
| `IcoEndDate` | `*string` | Optional | ICO end date |
| `ShortDesc` | `*string` | Optional | Short description |
| `Description` | `*string` | Optional | Detailed description |
| `Links` | `map[string]string` | Optional | ICO related links |
| `SoftcapCurrency` | `*string` | Optional | Softcap currency |
| `HardcapCurrency` | `*string` | Optional | Hardcap currency |
| `TotalRaisedCurrency` | `*string` | Optional | Total raised currency |
| `SoftcapAmount` | [`*float64`](../../doc/models/precision.md) | Optional | Softcap amount |
| `HardcapAmount` | [`*float64`](../../doc/models/precision.md) | Optional | Hardcap amount |
| `TotalRaised` | [`*float64`](../../doc/models/precision.md) | Optional | Total raised amount |
| `QuotePreSaleCurrency` | `*string` | Optional | Quote pre-sale currency |
| `BasePreSaleAmount` | [`*float64`](../../doc/models/precision.md) | Optional | Base pre-sale amount |
| `QuotePreSaleAmount` | [`*float64`](../../doc/models/precision.md) | Optional | Quote pre-sale amount |
| `QuotePublicSaleCurrency` | `*string` | Optional | Quote public sale currency |
| `BasePublicSaleAmount` | [`*float64`](../../doc/models/precision.md) | Optional | Base public sale amount |
| `QuotePublicSaleAmount` | [`*float64`](../../doc/models/precision.md) | Optional | Quote public sale amount |
| `AcceptingCurrencies` | `*string` | Optional | Accepting currencies |
| `CountryOrigin` | `*string` | Optional | Country of origin |
| `PreSaleStartDate` | `*string` | Optional | Pre-sale start date |
| `PreSaleEndDate` | `*string` | Optional | Pre-sale end date |
| `WhitelistUrl` | `*string` | Optional | Whitelist URL |
| `WhitelistStartDate` | `*string` | Optional | Whitelist start date |
| `WhitelistEndDate` | `*string` | Optional | Whitelist end date |
| `BountyDetailUrl` | `*string` | Optional | Bounty detail URL |
| `AmountForSale` | [`*float64`](../../doc/models/precision.md) | Optional | Amount for sale |
| `KycRequired` | `*bool` | Optional | KYC required |
| `WhitelistAvailable` | `*bool` | Optional | Whitelist available |
| `PreSaleAvailable` | `*bool` | Optional | Pre-sale available |
| `PreSaleEnded` | `*bool` | Optional | Pre-sale ended |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    icoData := models.IcoData{
        IcoStartDate:            models.ToPointer("ico_start_date8"),
        IcoEndDate:              models.ToPointer("ico_end_date4"),
        ShortDesc:               models.ToPointer("short_desc2"),
        Description:             models.ToPointer("description0"),
        Links:                   map[string]string{
            "key0": "links6",
        },
        AdditionalProperties:    map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```



# Nf Ts List

*This model accepts additional fields of type interface{}.*

## Structure

`NfTsList`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | NFT collection ID |
| `ContractAddress` | `string` | Required | NFT collection contract address |
| `Name` | `string` | Required | NFT collection name |
| `AssetPlatformId` | `string` | Required | NFT collection asset platform ID |
| `Symbol` | `string` | Required | NFT collection symbol |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    nfTsList := models.NfTsList{
        Id:                   "id8",
        ContractAddress:      "contract_address2",
        Name:                 "name8",
        AssetPlatformId:      "asset_platform_id0",
        Symbol:               "symbol0",
        AdditionalProperties: map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


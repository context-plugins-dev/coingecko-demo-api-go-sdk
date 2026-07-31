
# Launchpad Details

Launchpad details for pump-style tokens

*This model accepts additional fields of type interface{}.*

## Structure

`LaunchpadDetails`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `GraduationPercentage` | [`*float64`](../../doc/models/precision.md) | Optional | - |
| `Completed` | `*bool` | Optional | - |
| `CompletedAt` | `models.Optional[string]` | Optional | - |
| `MigratedDestinationPoolAddress` | `models.Optional[string]` | Optional | - |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    launchpadDetails := models.LaunchpadDetails{
        GraduationPercentage:           models.ToPointer(float64(117.62)),
        Completed:                      models.ToPointer(false),
        CompletedAt:                    models.NewOptional(models.ToPointer("completed_at4")),
        MigratedDestinationPoolAddress: models.NewOptional(models.ToPointer("migrated_destination_pool_address8")),
        AdditionalProperties:           map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


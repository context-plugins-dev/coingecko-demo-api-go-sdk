
# Community Data

Community engagement data

*This model accepts additional fields of type interface{}.*

## Structure

`CommunityData`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FacebookLikes` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Number of Facebook likes |
| `RedditAveragePosts48H` | [`*float64`](../../doc/models/precision.md) | Optional | Average Reddit posts in 48 hours |
| `RedditAverageComments48H` | [`*float64`](../../doc/models/precision.md) | Optional | Average Reddit comments in 48 hours |
| `RedditSubscribers` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Number of Reddit subscribers |
| `RedditAccountsActive48H` | [`*float64`](../../doc/models/precision.md) | Optional | Active Reddit accounts in 48 hours |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    communityData := models.CommunityData{
        FacebookLikes:            models.NewOptional(models.ToPointer(float64(31.48))),
        RedditAveragePosts48H:    models.ToPointer(float64(235.54)),
        RedditAverageComments48H: models.ToPointer(float64(150.94)),
        RedditSubscribers:        models.NewOptional(models.ToPointer(float64(249.64))),
        RedditAccountsActive48H:  models.ToPointer(float64(96.46)),
        AdditionalProperties:     map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


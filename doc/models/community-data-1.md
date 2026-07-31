
# Community Data 1

Community data

*This model accepts additional fields of type interface{}.*

## Structure

`CommunityData1`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `FacebookLikes` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Facebook likes |
| `RedditAveragePosts48H` | [`*float64`](../../doc/models/precision.md) | Optional | Reddit average posts in 48 hours |
| `RedditAverageComments48H` | [`*float64`](../../doc/models/precision.md) | Optional | Reddit average comments in 48 hours |
| `RedditSubscribers` | [`*float64`](../../doc/models/precision.md) | Optional | Reddit subscribers |
| `RedditAccountsActive48H` | [`*float64`](../../doc/models/precision.md) | Optional | Reddit active accounts in 48 hours |
| `TelegramChannelUserCount` | [`models.Optional[float64]`](../../doc/models/precision.md) | Optional | Telegram channel user count |
| `AdditionalProperties` | `map[string]interface{}` | Optional | - |

## Example

```go
package main

import (
    "coinGeckoDemoApi/models"
)

func main() {
    communityData1 := models.CommunityData1{
        FacebookLikes:            models.NewOptional(models.ToPointer(float64(221.52))),
        RedditAveragePosts48H:    models.ToPointer(float64(169.58)),
        RedditAverageComments48H: models.ToPointer(float64(39.1)),
        RedditSubscribers:        models.ToPointer(float64(59.6)),
        RedditAccountsActive48H:  models.ToPointer(float64(93.58)),
        AdditionalProperties:     map[string]interface{}{
            "exampleAdditionalProperty": interface{}("[key1, val1][key2, val2]"),
        },
    }

}
```


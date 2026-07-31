
# Exchange Volume Chart

Volume chart data points as [timestamp, volume_in_btc] pairs

## Class Name

`ExchangeVolumeChart`

## Cases

| Type | Factory Method |
|  --- | --- |
| [`float64`](../../../doc/models/precision.md) | models.ExchangeVolumeChartContainer.FromPrecision(float64 precision) |
| `string` | models.ExchangeVolumeChartContainer.FromString(string mString) |

## float64

### Initialization Code

#### Example

```go
value := models.ExchangeVolumeChartContainer.FromPrecision(float64(0))
```

## string

### Initialization Code

#### Example

```go
value := models.ExchangeVolumeChartContainer.FromString("String0")
```


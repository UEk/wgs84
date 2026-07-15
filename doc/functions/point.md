[**micro-wgs84**](../README.md)

***

[micro-wgs84](../globals.md) / point

# Function: point()

> **point**(`lat`, `lon`, `height?`): [`Point`](../interfaces/Point.md)

Defined in: [index.ts:18](https://github.com/UEk/wgs84/blob/7741f3b80bcedbb2f9e156abf7567d1841c08494/src/index.ts#L18)

creates a GeoJSON Point
will throw for impossible input

## Parameters

### lat

`number`

in degrees, has to be -90 < lat < 90

### lon

`number`

in degrees, has to be -180 <= lon <= 180

### height?

`number`

in meters

## Returns

[`Point`](../interfaces/Point.md)

GeoJSON Point

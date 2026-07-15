[**micro-wgs84**](../README.md)

***

[micro-wgs84](../globals.md) / pointAbove

# Function: pointAbove()

> **pointAbove**(`origin`, `dH`): [`Point`](../interfaces/Point.md)

Defined in: [index.ts:131](https://github.com/UEk/wgs84/blob/7741f3b80bcedbb2f9e156abf7567d1841c08494/src/index.ts#L131)

Gives a new point at a height dH above the current point
will throw for impossible input

## Parameters

### origin

[`Point`](../interfaces/Point.md)

the origin point in GeoJson

### dH

`number`

the distance up in meters, negative number gives a lower height

## Returns

[`Point`](../interfaces/Point.md)

GeoJson Point

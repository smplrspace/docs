---
sidebar_position: 7
---

# Geometry

## getPolylineLength

To measure the length of a line or polyline, you can call the following query.

```ts
smplrClient.getPolylineLength({
  line: {
    levelIndex: number
    x: number
    z: number
    elevation: number
  }[]
  unit?: 'ft' | 'm' | 'cm' | 'mm'
}): number
```

- `line` - the polyline you want to compute the length for. It has the same schema as the coordinates from the [polyline data layers](/api-reference/space/data-layers#polyline-layer).
- `unit` - _optional_ - your unit of choice. _Default value: m_

## getPolylineMidpoint

To get the midpoint of a line or polyline (the point at the geometric center of the line's length), you can call the following query. This is useful to position labels or anchors at the center of a polyline.

```ts
smplrClient.getPolylineMidpoint({
  line: {
    levelIndex: number
    x: number
    z: number
    elevation: number
  }[]
}): {
  levelIndex: number
  x: number
  z: number
  elevation: number
}
```

- `line` - the polyline you want to compute the midpoint for. It has the same schema as the coordinates from the [polyline data layers](/api-reference/space/data-layers#polyline-layer).

## doSegmentsIntersect

To check whether two line segments intersect, you can call the following query.

```ts
smplrClient.doSegmentsIntersect({
  segment1: {
    start: {
      levelIndex: number
      x: number
      z: number
    }
    end: {
      levelIndex: number
      x: number
      z: number
    }
  }
  segment2: {
    start: {
      levelIndex: number
      x: number
      z: number
    }
    end: {
      levelIndex: number
      x: number
      z: number
    }
  }
}): boolean
```

- `segment1` - the first line segment defined by its start and end points.
- `segment2` - the second line segment defined by its start and end points.

Returns `true` if the segments intersect, `false` otherwise.

## getPolygonArea

To measure the area of a polygon, you can call the following query. This will respect holes, so holes area is not included in the result.

```ts
smplrClient.getPolygonArea({
  polygon: {
    levelIndex: number
    x: number
    z: number
  }[] | {
    levelIndex: number
    x: number
    z: number
  }[][]
  unit?: 'sqft' | 'sqm'
}): number
```

- `polygon` - the polygon you want to compute the length for. It has the same schema as the coordinates from the [polygon data layers](/api-reference/space/data-layers#polygon-layer).
- `unit` - _optional_ - your unit of choice. _Default value: sqm_

## getPolygonCenter

To get the center point of a polygon, you can call the following query.

```ts
smplrClient.getPolygonCenter({
  polygon: {
    levelIndex: number
    x: number
    z: number
  }[] | {
    levelIndex: number
    x: number
    z: number
  }[][]
}): {
  levelIndex: number
  x: number
  z: number
}
```

- `polygon` - the polygon you want to get the center for. It has the same schema as the coordinates from the [polygon data layers](/api-reference/space/data-layers#polygon-layer).

## growPolygon

To grow or shrink a polygon by a fixed distance, you can call the following query. Every edge moves by the same distance, so long and short sides move alike, unlike scaling the polygon about its center. This is useful to draw a band just outside a building's facade, for example from [getLevelAutomaticGround](/api-reference/queryclient/levels-rooms#getlevelautomaticground), or to keep a data layer clear of the walls.

```ts
smplrClient.growPolygon({
  polygon: {
    levelIndex: number
    x: number
    z: number
  }[] | {
    levelIndex: number
    x: number
    z: number
  }[][]
  distance: number
}): {
  levelIndex: number
  x: number
  z: number
}[] | {
  levelIndex: number
  x: number
  z: number
}[][]
```

- `polygon` - the polygon you want to grow or shrink. It has the same schema as the coordinates from the [polygon data layers](/api-reference/space/data-layers#polygon-layer). It must be a valid simple polygon: it does not cross or touch itself, it has an area, and its holes are inside its outer ring and do not overlap each other (a hole may touch the outer ring or another hole at a single point).
- `distance` - how far each edge moves, in meters. A positive value grows the polygon, a negative value shrinks it. Holes move the other way by the same distance: growing the polygon shrinks its holes, shrinking it grows them.

Returns the polygon in the same shape as the input: a single ring for a single ring, and a list of rings (outer ring first, then holes) for a polygon with holes. Corners stay sharp, but a very sharp corner is cut off where its tip would go further than 5 times `distance`. A hole that shrinks away is left out of the result. A single ring always comes back as a single ring, even when growing it closes a hole, for example a U shape whose arms meet. The points do not keep the input's order or starting point.

Returns an empty array when shrinking splits the polygon into several pieces or makes it disappear.

Throws an error when the polygon has fewer than 3 points, when it is not a valid simple polygon, or when `distance` is not a finite number.

## getPointsBoundingBox

To get the bounding box of a set of points, you can call the following query. The bounding box is defined as a polygon which is always straight with respect to the (x, z) axes.

```ts
smplrClient.getPointsBoundingBox({
  points: {
    levelIndex: number
    x: number
    z: number
  }[]
  padding?: number
}): {
  levelIndex: number
  x: number
  z: number
}[]
```

- `points` - the array of points you want to compute the bounding box for.
- `padding` - _optional_ - minimum space between the points and the bounding box in meters. _Default value: 0_

## getPointsConcaveHull

The concave hull of a set of points is the smallest polygon that contains all the points, similar to a contour. To get the concave hull of a set of points, you can call the following query.

Note that concave hulls are not suitable for sparse points, and you should use a convex hull instead – [get in touch](mailto:support@smplrspace.com) if you need this.

Similarly, walls (or any data represented by lines or polygons) are typically not suitable for pure concave hulls — we have a dedicated query for such data with [getLinesConcaveHull](#getlinesconcavehull) below.

```ts
smplrClient.getPointsConcaveHull({
  points: {
    levelIndex: number
    x: number
    z: number
  }[]
  simplify?: boolean
  simplifyTolerance?: number
}): {
  levelIndex: number
  x: number
  z: number
}[]
```

- `points` - the array of points you want to compute the bounding box for.
- `simplify` - _optional_ - whether the returned hull should be simplified, which means consecutive points that are aligned will be removed to keep only the first and the last. _Default value: true_
- `simplifyTolerance` - _optional_ - authorized distance from the alignment used during the simplification process, given in meters. _Default value: 0.005_

## getLinesConcaveHull

The concave hull of a set of lines is the smallest polygon that contains all the lines without "breaking" any of them, which makes it more suitable for "continuous" data (like walls) than the pure concave hulls computed in [getPointsConcaveHull](#getpointsconcavehull). It is similar to a contour. To get the concave hull of a set of lines, you can call the following query.

```ts
smplrClient.getLinesConcaveHull({
  lines: {
    levelIndex: number
    x: number
    z: number
  }[][]
  simplify?: boolean
  simplifyTolerance?: number
}): {
  levelIndex: number
  x: number
  z: number
}[]
```

- `lines` - the array of lines you want to compute the bounding box for.
- `simplify` - _optional_ - whether the returned hull should be simplified, which means consecutive points that are aligned will be removed to keep only the first and the last. _Default value: true_
- `simplifyTolerance` - _optional_ - authorized distance from the alignment used during the simplification process, given in meters. _Default value: 0.005_

## isPointInPolygon

To know whether a point is contained within an area defined by a polygon, you can call the following query. This will respect holes, so if the point is in the hole of the polygon, it will return false.

```ts
smplrClient.isPointInPolygon({
  point: {
    levelIndex: number
    x: number
    z: number
  }
  polygon: {
    levelIndex: number
    x: number
    z: number
  }[] | {
    levelIndex: number
    x: number
    z: number
  }[][]
}): boolean
```

- `point` - the point coordinates in 2D, with the same schema as `polygon` below.
- `polygon` - the polygon in which the point should be located or not. It has the same schema as the coordinates from the [polygon data layers](/api-reference/space/data-layers#polygon-layer). It is assumed here that all coordinates have the same `levelIndex` value.

A similar query is available for furniture pieces, see [isFurnitureInPolygon](/api-reference/queryclient/furniture#isfurnitureinpolygon).

## isPolygonAInPolygonB

To check whether a polygon is completely contained within another polygon, you can call the following query. This function ignores holes, so it only relies on the outer ring of the polygons.

```ts
smplrClient.isPolygonAInPolygonB({
  a: {
    levelIndex: number
    x: number
    z: number
  }[] | {
    levelIndex: number
    x: number
    z: number
  }[][]
  b: {
    levelIndex: number
    x: number
    z: number
  }[] | {
    levelIndex: number
    x: number
    z: number
  }[][]
}): boolean
```

- `a` - the polygon that should be checked if it's inside polygon B. It has the same schema as the coordinates from the [polygon data layers](/api-reference/space/data-layers#polygon-layer).
- `b` - the polygon that should contain polygon A. It has the same schema as the coordinates from the [polygon data layers](/api-reference/space/data-layers#polygon-layer).

Returns `true` if polygon A is completely inside polygon B, `false` otherwise.

## fitRectangleInPolygon

To find the optimal position and rotation for a rectangle within a polygon, you can call the following query. This is useful for a number of applications: space planning, furniture placement, or to optimize the size of logos to specific spaces (units) when using the [poster data layer](/api-reference/space/data-layers#poster-layer). This function ignores holes, so it only relies on the outer ring of the polygon.

```ts
smplrClient.fitRectangleInPolygon({
  polygon: {
    levelIndex: number
    x: number
    z: number
  }[] | {
    levelIndex: number
    x: number
    z: number
  }[][]
  width: number
  height: number
  rotationRange?: number | [number, number]
  rotationAngles?: number[]
  angleWeights?: Record<number, number>
  gridSize?: number
  paddingPercent?: number
  maxAreaSqm?: number
}): {
  center: {
    levelIndex: number
    x: number
    z: number
  }
  width: number
  height: number
  rotation: number
}
```

- `polygon` - the polygon in which to fit the rectangle. It has the same schema as the coordinates from the [polygon data layers](/api-reference/space/data-layers#polygon-layer).
- `width` & `height` - the width and height of the rectangle. It is only used to maintain its aspect ratio.
- `rotationRange` - _optional_ - the range of allowed rotation of the resulting rectangle, in degrees, counterclockwise. Can be a single number (tested range will be `[-value, value]`) or a tuple of `[min, max]`. The algorithm tests rotation angles that are multiples of 15° within the specified range. Ignored if `rotationAngles` is set. _Default value: 0 (no rotation)_
- `rotationAngles` - _optional_ - an explicit set of candidate rotation angles to test, in degrees, counterclockwise, instead of every multiple of 15° in `rotationRange` (for example `[0, 45, -45, 90, -90]`). Setting this is what opts into the `angleWeights` preference scoring below; `rotationRange` is ignored when this is set (a warning is logged if both are provided). _Default value: none - falls back to `rotationRange`_
- `angleWeights` - _optional_ - only used when `rotationAngles` is set. Maps a candidate angle (in degrees) to a preference weight, so the algorithm can favor a visually preferable angle over one that only wins by a small margin on size: `score = drawnScale * angleWeight * centerBonus`, where `drawnScale` is the size the rectangle is actually drawn at, after `paddingPercent` and any `maxAreaSqm` cap have been applied. An angle from `rotationAngles` with no matching key uses the weight of its nearest listed angle. _Default value: `{ 0: 1, 45: 0.6, -45: 0.6, 90: 0.7, -90: 0.7 }`_. For a plain rectangular polygon, `90` and `-90` fit equally well (rotating either way just swaps width and height), so if both are offered at equal weight the winner comes down to an arbitrary per-polygon margin rather than anything visually meaningful — a genuine coin flip that can pick a different sign on similar-looking neighboring units. If that inconsistency is undesirable, include only one of `90`/`-90`. This does **not** apply to `45`/`-45`: those correspond to genuinely different diagonal wall orientations (`/` vs `\`), so a polygon usually fits meaningfully better at one than the other — keep both unless you specifically want to forbid one diagonal direction.
- `gridSize` - _optional_ - the number of rows and columns in the grid used to search the best location. Bigger values are more precise but slower. _Default value: 50_
- `paddingPercent` - _optional_ - padding to add around the fitted rectangle, expressed as a percentage of the size. For example, 10 means 10% padding on each side. _Default value: 0_
- `maxAreaSqm` - _optional_ - caps the fitted rectangle's area, in square meters, so that polygons large enough all yield the same-size rectangle and only smaller polygons shrink to fit. Clamped on area (not on the longer edge), so a wide and a tall rectangle carry the same visual weight. The rectangle is re-centered among the candidates that admit the capped size, since the largest-area center is not necessarily the best center once the size is reduced. _Default value: none (no cap)_

Returns an object with the optimal `center` position, `width` and `height` in meters, and `rotation` (in degrees) of the fitted rectangle. Use [getRectangleCorners](#getrectanglecorners) to get the corner coordinates.

## getRectangleCorners

To get the corner coordinates of a rectangle given its center, dimensions, and rotation, you can call the following query. This is particularly useful after calling [fitRectangleInPolygon](#fitrectangleinpolygon).

```ts
smplrClient.getRectangleCorners({
  center: {
    levelIndex: number
    x: number
    z: number
  }
  width: number
  height: number
  rotation: number
}): {
  levelIndex: number
  x: number
  z: number
}[]
```

- `center` - the center point of the rectangle.
- `width` - the width of the rectangle in meters.
- `height` - the height of the rectangle in meters.
- `rotation` - the rotation of the rectangle in degrees.

Returns an array of 4 corner coordinates in counter-clockwise order starting from the bottom-left corner.

## convertSmplrToGPSCoordinates

To convert a point's local coordinates (`x`, `z`) in a space into its geographic coordinates (`lng`, `lat`), you can call the following query. The space must be geolocated (georeferenced) in the editor — otherwise this query throws.

```ts
smplrClient.convertSmplrToGPSCoordinates({
  spaceId: string
  point: {
    levelIndex: number
    x: number
    z: number
  }
}): Promise<{
  lng: number
  lat: number
}>
```

- `spaceId` - unique identifier of the space in Smplrspace, something like "spc_xxx".
- `point` - the local coordinates to convert. It has the same schema as the coordinates from the [point data layers](/api-reference/space/data-layers#point-layer).

To convert many points in a single call, pass an array as `points` instead of `point`, and the query returns an array in the same order.

```ts
smplrClient.convertSmplrToGPSCoordinates({
  spaceId: string
  points: {
    levelIndex: number
    x: number
    z: number
  }[]
}): Promise<{
  lng: number
  lat: number
}[]>
```

## convertSmplrToGPSCoordinatesFromCache

This is the synchronous equivalent of the query right above.

```ts
smplrClient.convertSmplrToGPSCoordinatesFromCache({
  spaceId: string
  point: {
    levelIndex: number
    x: number
    z: number
  }
}): {
  lng: number
  lat: number
}
```

As with the asynchronous version, you can pass an array as `points` instead of `point` to convert many points in a single call, and the query returns an array in the same order.

```ts
smplrClient.convertSmplrToGPSCoordinatesFromCache({
  spaceId: string
  points: {
    levelIndex: number
    x: number
    z: number
  }[]
}): {
  lng: number
  lat: number
}[]
```

where `spaceId`, `point`, and `points` are as defined in `convertSmplrToGPSCoordinates`.

## convertGPSToSmplrCoordinates

To convert geographic coordinates (`lng`, `lat`) into local coordinates (`x`, `z`) in a space, you can call the following query. The space must be geolocated (georeferenced) in the editor — otherwise this query throws.

Because a geographic position is the same regardless of the floor, you pass the `levelIndex` you want the resulting local coordinates to be associated with.

```ts
smplrClient.convertGPSToSmplrCoordinates({
  spaceId: string
  levelIndex: number
  point: {
    lng: number
    lat: number
  }
}): Promise<{
  levelIndex: number
  x: number
  z: number
}>
```

- `spaceId` - unique identifier of the space in Smplrspace, something like "spc_xxx".
- `levelIndex` - zero-based index of the level to associate the resulting local coordinates with. Refer to the [Furniture interface](/api-reference/queryclient/furniture#furniture-interface) to learn more.
- `point` - the geographic coordinates to convert.

To convert many points in a single call, pass an array as `points` instead of `point`, and the query returns an array in the same order.

```ts
smplrClient.convertGPSToSmplrCoordinates({
  spaceId: string
  levelIndex: number
  points: {
    lng: number
    lat: number
  }[]
}): Promise<{
  levelIndex: number
  x: number
  z: number
}[]>
```

## convertGPSToSmplrCoordinatesFromCache

This is the synchronous equivalent of the query right above.

```ts
smplrClient.convertGPSToSmplrCoordinatesFromCache({
  spaceId: string
  levelIndex: number
  point: {
    lng: number
    lat: number
  }
}): {
  levelIndex: number
  x: number
  z: number
}
```

As with the asynchronous version, you can pass an array as `points` instead of `point` to convert many points in a single call, and the query returns an array in the same order.

```ts
smplrClient.convertGPSToSmplrCoordinatesFromCache({
  spaceId: string
  levelIndex: number
  points: {
    lng: number
    lat: number
  }[]
}): {
  levelIndex: number
  x: number
  z: number
}[]
```

where `spaceId`, `levelIndex`, `point`, and `points` are as defined in `convertGPSToSmplrCoordinates`.

## Need any other data?

[Get in touch](mailto:support@smplrspace.com) with any use-case that would require new queries to be exposed.

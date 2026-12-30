---
title: "SpatialReferenceSystem.GetAxis"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem metod. Hämta axel som beskriver dimensionen"
type: docs
weight: 200
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/
---
## SpatialReferenceSystem.GetAxis method

Hämta [`Axis`](../../axis/) som beskriver dimension.

```csharp
public abstract Axis GetAxis(int dimension)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| dimension | Int32 | Antal dimensioner. |

### Returvärde

Axel som beskriver dimension.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | *dimension* är mindre än 0 eller större än eller lika med [`DimensionsCount`](../dimensionscount/) |

### Se även

* class [Axis](../../axis/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



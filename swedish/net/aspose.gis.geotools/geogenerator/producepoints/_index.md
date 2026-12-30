---
title: "GeoGenerator.ProducePoints"
second_title: "Aspose.GIS för .NET API-referens"
description: "GeoGenerator metod. Skapar en array av punkter som tillhör det specificerade området"
type: docs
weight: 20
url: /sv/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

Skapar en array av punkter som tillhör det angivna området.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | Extent | Specificerat område (se [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | Punkt‑skapandealternativ (se [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### Returvärde

Array av punkter (se uppräkning av [`IGeometry`](../../../aspose.gis.geometries/igeometry/)).

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Antalet punkter måste vara större än ett. |
| NullReferenceException | Omfånget måste ha ett värde (får inte vara NULL). |

### Se även

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



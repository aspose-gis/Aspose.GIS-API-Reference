---
title: "GeoGenerator.ProducePolygons"
second_title: "Aspose.GIS för .NET API-referens"
description: "GeoGenerator-metod. Skapar en ny IPolygon‑enumerator med ett givet antal slumpmässiga objekt, alla inom ett givet omfång"
type: docs
weight: 30
url: /sv/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Skapar en ny IPolygon Enumerator med ett angivet antal slumpmässiga objekt, alla inom ett angivet omfång.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | Extent | Specificerat område (se [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Alternativ för polygon-skapande (se [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Returvärde

Array av polygoner (se uppräkning av [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Antalet polygoner måste vara större än ett. |
| NullReferenceException | Omfång måste ha ett värde (får inte vara NULL) |
| ArgumentException | Det minsta och största längden måste vara olika och större än 0 |
| ArgumentException | Den största längden måste vara större än den minsta |

### Se även

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



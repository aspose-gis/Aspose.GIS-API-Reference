---
title: "GeoGenerator.ProduceStars"
second_title: "Aspose.GIS för .NET API-referens"
description: "GeoGenerator metod. Skapar en array av stjärnor, alla inom ett givet omfång"
type: docs
weight: 40
url: /sv/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

Skapar en array av stjärnor, alla inom ett angivet omfång.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | Extent | Specificerat område (se [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | Polygon‑skapandealternativ (se [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### Returvärde

Array av stjärnor (se uppräkning av [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Antalet stjärnor måste vara större än ett. |
| NullReferenceException | Omfång måste ha ett värde (får inte vara NULL) |
| ArgumentException | Det minsta och största längden måste vara olika och större än 3 |
| ArgumentException | Den största längden måste vara större än den minsta |

### Se även

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



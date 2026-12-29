---
title: "GeoGenerator.ProduceStars"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeoGenerator methode. Maakt een array van sterren, allemaal binnen een gegeven extent"
type: docs
weight: 40
url: /nl/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

Maakt een array van sterren, allemaal binnen een opgegeven extent.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | Extent | Gespecificeerd gebied (zie [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | Polygon-aanmaakopties (zie [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### Retourwaarde

Array van sterren (zie enumeratie van [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Aantal sterren moet groter dan één zijn. |
| NullReferenceException | Extent moet een waarde hebben (mag niet NULL zijn) |
| ArgumentException | De minimum- en maximumlengtes moeten ongelijk zijn en groter dan 3 |
| ArgumentException | De maximumlengte moet groter zijn dan de minimum |

### Zie ook

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



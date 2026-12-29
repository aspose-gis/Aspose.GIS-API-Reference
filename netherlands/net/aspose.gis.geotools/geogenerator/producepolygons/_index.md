---
title: "GeoGenerator.ProducePolygons"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeoGenerator-methode. Maakt een nieuwe IPolygon Enumerator met een opgegeven aantal willekeurige items, allemaal binnen een opgegeven extent."
type: docs
weight: 30
url: /nl/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Maakt een nieuwe IPolygon Enumerator aan met een opgegeven aantal willekeurige items, allemaal binnen een opgegeven extent.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | Extent | Gespecificeerd gebied (zie [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Polygooncreatie-opties (zie [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Retourwaarde

Array van polygonen (zie enumeratie van [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Aantal polygonen moet groter dan één zijn. |
| NullReferenceException | Extent moet een waarde hebben (mag niet NULL zijn) |
| ArgumentException | De minimum- en maximumlengtes moeten ongelijk en groter dan 0 zijn. |
| ArgumentException | De maximumlengte moet groter zijn dan de minimum |

### Zie ook

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



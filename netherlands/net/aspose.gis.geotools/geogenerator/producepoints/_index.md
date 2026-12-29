---
title: "GeoGenerator.ProducePoints"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeoGenerator methode. Maakt een array van punten die behoren tot het gespecificeerde gebied"
type: docs
weight: 20
url: /nl/net/aspose.gis.geotools/geogenerator/producepoints/
---
## GeoGenerator.ProducePoints method

Maakt een array van punten die behoren tot het opgegeven gebied.

```csharp
public static IEnumerable<IGeometry> ProducePoints(Extent rect, PointGeneratorOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | Extent | Gespecificeerd gebied (zie [`Extent`](../../../aspose.gis/extent/)). |
| options | PointGeneratorOptions | Punt-aanmaakopties (zie [`PointGeneratorOptions`](../../pointgeneratoroptions/)). |

### Retourwaarde

Array van punten (zie enumeratie van [`IGeometry`](../../../aspose.gis.geometries/igeometry/)).

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Aantal punten moet groter dan één zijn. |
| NullReferenceException | Extent moet een waarde hebben (mag niet NULL zijn). |

### Zie ook

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../../../aspose.gis/extent/)
* class [PointGeneratorOptions](../../pointgeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



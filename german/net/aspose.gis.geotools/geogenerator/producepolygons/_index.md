---
title: "GeoGenerator.ProducePolygons"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "GeoGenerator-Methode. Erstellt einen neuen IPolygon-Enumerator mit einer angegebenen Anzahl zufälliger Elemente, die alle innerhalb eines angegebenen Ausdehnungsbereichs liegen."
type: docs
weight: 30
url: /de/net/aspose.gis.geotools/geogenerator/producepolygons/
---
## GeoGenerator.ProducePolygons method

Erstellt einen neuen IPolygon Enumerator mit einer angegebenen Anzahl zufälliger Elemente, die alle innerhalb eines angegebenen Ausdehnungsbereichs liegen.

```csharp
public static IEnumerable<IPolygon> ProducePolygons(Extent rect, PolygonGeneratorOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rect | Extent | Angegebener Bereich (siehe [`Extent`](../../../aspose.gis/extent/)) |
| options | PolygonGeneratorOptions | Optionen zur Polygonerstellung (siehe [`PolygonGeneratorOptions`](../../polygongeneratoroptions/)) |

### Rückgabewert

Array von Polygonen (siehe Aufzählung von [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Die Anzahl der Polygone muss größer als eins sein. |
| NullReferenceException | Extent muss einen Wert haben (darf nicht NULL sein) |
| ArgumentException | Die minimale und maximale Länge müssen ungleich und größer als 0 sein. |
| ArgumentException | Die maximale Länge muss größer als die minimale sein. |

### Siehe auch

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [PolygonGeneratorOptions](../../polygongeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



---
title: "GeoGenerator.ProduceStars"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "GeoGenerator Methode. Erstellt ein Array von Sternen, die alle innerhalb eines angegebenen Ausdehnungsbereichs liegen."
type: docs
weight: 40
url: /de/net/aspose.gis.geotools/geogenerator/producestars/
---
## GeoGenerator.ProduceStars method

Erstellt ein Array von Sternen, die alle innerhalb eines angegebenen Ausdehnungsbereichs liegen.

```csharp
public static IEnumerable<IPolygon> ProduceStars(Extent rect, StarGeneratorOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rect | Extent | Angegebener Bereich (siehe [`Extent`](../../../aspose.gis/extent/)) |
| options | StarGeneratorOptions | Optionen zur Polygonerstellung (siehe [`StarGeneratorOptions`](../../stargeneratoroptions/)) |

### Rückgabewert

Array von Sternen (siehe Aufzählung von [`IPolygon`](../../../aspose.gis.geometries/ipolygon/))

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Die Anzahl der Sterne muss größer als eins sein. |
| NullReferenceException | Extent muss einen Wert haben (darf nicht NULL sein) |
| ArgumentException | Die minimale und maximale Länge müssen ungleich und größer als 3 sein. |
| ArgumentException | Die maximale Länge muss größer als die minimale sein. |

### Siehe auch

* interface [IPolygon](../../../aspose.gis.geometries/ipolygon/)
* class [Extent](../../../aspose.gis/extent/)
* class [StarGeneratorOptions](../../stargeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



---
title: "GeoGenerator.ProduceLines"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "GeoGenerator-Methode. Erstellt einen neuen ILineString-Enumerator mit einer angegebenen Anzahl zufälliger Elemente, die alle innerhalb eines angegebenen Ausdehnungsbereichs liegen."
type: docs
weight: 10
url: /de/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Erstellt einen neuen ILineString Enumerator mit einer angegebenen Anzahl zufälliger Elemente, die alle innerhalb eines angegebenen Ausdehnungsbereichs liegen.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| rect | Extent | Angegebener Bereich (siehe [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Optionen zur Linenerstellung (siehe [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Rückgabewert

Array von Linien (siehe Aufzählung von [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentOutOfRangeException | Die Anzahl der Linien muss größer als eins sein. |
| NullReferenceException | Extent muss einen Wert haben (darf nicht NULL sein) |

### Siehe auch

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



---
title: "GeoGenerator.ProduceLines"
second_title: "Aspose.GIS för .NET API-referens"
description: "GeoGenerator-metod. Skapar en ny ILineString‑enumerator med ett givet antal slumpmässiga objekt, alla inom ett givet omfång"
type: docs
weight: 10
url: /sv/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Skapar en ny ILineString Enumerator med ett angivet antal slumpmässiga objekt, alla inom ett angivet omfång.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| rect | Extent | Specificerat område (se [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Alternativ för linjeskapande (se [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Returvärde

Array av linjer (se uppräkning av [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentOutOfRangeException | Antalet linjer måste vara större än ett. |
| NullReferenceException | Omfång måste ha ett värde (får inte vara NULL) |

### Se även

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



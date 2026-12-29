---
title: "GeoGenerator.ProduceLines"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "GeoGenerator-methode. Maakt een nieuwe ILineString Enumerator met een opgegeven aantal willekeurige items, allemaal binnen een opgegeven extent."
type: docs
weight: 10
url: /nl/net/aspose.gis.geotools/geogenerator/producelines/
---
## GeoGenerator.ProduceLines method

Maakt een nieuwe ILineString Enumerator aan met een opgegeven aantal willekeurige items, allemaal binnen een opgegeven extent.

```csharp
public static IEnumerable<ILineString> ProduceLines(Extent rect, LineGeneratorOptions options)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| rect | Extent | Gespecificeerd gebied (zie [`Extent`](../../../aspose.gis/extent/)) |
| options | LineGeneratorOptions | Lijncreatie-opties (zie [`LineGeneratorOptions`](../../linegeneratoroptions/)) |

### Retourwaarde

Array van lijnen (zie enumeratie van [`ILineString`](../../../aspose.gis.geometries/ilinestring/))

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| ArgumentOutOfRangeException | Aantal lijnen moet groter dan één zijn. |
| NullReferenceException | Extent moet een waarde hebben (mag niet NULL zijn) |

### Zie ook

* interface [ILineString](../../../aspose.gis.geometries/ilinestring/)
* class [Extent](../../../aspose.gis/extent/)
* class [LineGeneratorOptions](../../linegeneratoroptions/)
* class [GeoGenerator](../)
* namespace [Aspose.Gis.GeoTools](../../geogenerator/)
* assembly [Aspose.GIS](../../../)



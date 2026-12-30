---
title: "Geometry.Difference"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Subtraherar en specificerad geometri från denna geometri."
type: docs
weight: 180
url: /sv/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

Subtraherar en specificerad geometri från denna geometri.

```csharp
public IGeometry Difference(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri att subtrahera. |

### Returvärde

En geometri som representerar skillnaden mellan denna geometri och ett argument. Resultatgeometrin innehåller en punktmängd som finns i denna geometri men inte i argumentet.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | *other* är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

### Se även

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



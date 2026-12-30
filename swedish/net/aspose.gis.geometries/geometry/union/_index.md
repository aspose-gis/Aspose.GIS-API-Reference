---
title: "Geometry.Union"
second_title: "Aspose.GIS för .NET API-referens"
description: "Geometry-metod. Förenar denna geometri och en specificerad geometri"
type: docs
weight: 440
url: /sv/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

Förenar den här geometrin och en angiven geometri.

```csharp
public IGeometry Union(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri att förena med. |

### Returvärde

En geometri som representerar en union av denna geometri och ett argument. Resultatgeometrin innehåller en punktmängd som finns i denna geometri eller i ett argument.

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



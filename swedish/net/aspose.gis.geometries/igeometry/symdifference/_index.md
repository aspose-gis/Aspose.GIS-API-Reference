---
title: "IGeometry.SymDifference"
second_title: "Aspose.GIS för .NET API-referens"
description: "IGeometry-metod. Skapar en symmetrisk differens mellan denna geometri och en specificerad geometri"
type: docs
weight: 330
url: /sv/net/aspose.gis.geometries/igeometry/symdifference/
---
## IGeometry.SymDifference method

Skapar en symmetrisk differens mellan den här geometrin och en angiven geometri.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| annan | IGeometry | En geometri att beräkna symmetrisk differens med. |

### Returvärde

En geometri som representerar en symmetrisk differens av denna geometri och ett argument. Resultatgeometrin innehåller en punktmängd som finns i en av geometrierna men inte i båda.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | *other* är `null`. |
| ArgumentException | En av geometrierna är ogiltig på ett sätt som gör att operationen inte kan slutföras. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för geometrier är inte ekvivalenta. Du kan använda [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) för att konvertera geometrier till samma rumsliga referenssystem. |

### Se även

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



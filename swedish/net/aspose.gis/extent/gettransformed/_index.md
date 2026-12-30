---
title: "Extent.GetTransformed"
second_title: "Aspose.GIS för .NET API-referens"
description: "Extent-metod. Returnerar ett nytt omfång i angivet SpatialReferenceSystem som innehåller detta omfång"
type: docs
weight: 150
url: /sv/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Returnerar ett nytt omfång i angivet [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) som innehåller detta omfång.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) att transformeras till. |

### Returvärde

Resultatet av transformationen av detta omfång till det angivna SRS.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Argumentet är `null`. |
| NotSupportedException | Transformation till den angivna SRS:en stöds inte. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Transformation misslyckades. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) för detta område är `null`. |

### Se även

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



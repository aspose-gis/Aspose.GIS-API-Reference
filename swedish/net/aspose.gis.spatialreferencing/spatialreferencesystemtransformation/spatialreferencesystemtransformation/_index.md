---
title: "SpatialReferenceSystemTransformation.SpatialReferenceSystemTransformation"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystemTransformation-konstruktor. Skapar en ny instans."
type: docs
weight: 10
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/spatialreferencesystemtransformation/
---
## SpatialReferenceSystemTransformation constructor

Skapar ny instans.

```csharp
public SpatialReferenceSystemTransformation(SpatialReferenceSystem sourceSrs, 
    SpatialReferenceSystem targetSrs)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| sourceSrs | SpatialReferenceSystem | Källa [`SpatialReferenceSystem`](../../spatialreferencesystem/). |
| targetSrs | SpatialReferenceSystem | Mål [`SpatialReferenceSystem`](../../spatialreferencesystem/). |

### Undantag

| undantag | villkor |
| --- | --- |
| NotSupportedException | Transformation mellan angivna rumsliga referenssystem stöds inte. |
| [TransformationException](../../transformationexception/) | Transformationen kunde inte skapas på grund av felaktiga parametrar i SRS. |

### Se även

* class [SpatialReferenceSystem](../../spatialreferencesystem/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)



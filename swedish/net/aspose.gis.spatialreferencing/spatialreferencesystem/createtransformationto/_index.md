---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-metod. Skapar transformation från detta SpatialReferenceSystem till ett annat SpatialReferenceSystem"
type: docs
weight: 180
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Ett annat `SpatialReferenceSystem`. |

### Returvärde

Transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`.

### Undantag

| undantag | villkor |
| --- | --- |
| NotSupportedException | Transformation mellan detta `SpatialReferenceSystem` och argumentet stöds inte. Detta kan inträffa eftersom en av projektionerna inte stöds, eller så är ett av systemen [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) eller [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/). |
| [TransformationException](../../transformationexception/) | Transformationen kunde inte skapas på grund av felaktiga parametrar i `SpatialReferenceSystem`. |

### Se även

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystemTransformation metod. Transformerar geometri från källans rumsliga referenssystem till målens rumsliga referenssystem"
type: docs
weight: 40
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Transformerar geometri från källans rumsliga referenssystem till målets rumsliga referenssystem.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| geometri | IGeometry | Geometri att transformera. |

### Returvärde

Ny geometri i målens rumsliga referenssystem.

### Undantag

| undantag | villkor |
| --- | --- |
| ArgumentNullException | Geometri är `null`. |
| ArgumentException | Geometrier [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) är inte `null` och är inte ekvivalent med [`Source`](../source/) |
| [TransformationException](../../transformationexception/) | Transformation misslyckades. |

### Se även

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)



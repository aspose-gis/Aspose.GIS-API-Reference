---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystemTransformation‑Methode. Transformiert Geometrie vom Quell‑Räumlichen Referenzsystem zum Ziel‑Räumlichen Referenzsystem."
type: docs
weight: 40
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Transformiert Geometrien vom Quell‑Räumlichen Referenzsystem zum Ziel‑Räumlichen Referenzsystem.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| Geometrie | IGeometry | Zu transformierende Geometrie. |

### Rückgabewert

Neue Geometrie im Ziel‑Räumlichen Referenzsystem.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| ArgumentNullException | Geometrie ist `null`. |
| ArgumentException | Geometrien [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) ist nicht `null` und ist nicht äquivalent zu [`Source`](../source/) |
| [TransformationException](../../transformationexception/) | Transformation fehlgeschlagen. |

### Siehe auch

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)



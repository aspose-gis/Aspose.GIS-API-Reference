---
title: "SpatialReferenceSystemTransformation.SpatialReferenceSystemTransformation"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystemTransformation‑Konstruktor. Erstellt eine neue Instanz"
type: docs
weight: 10
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/spatialreferencesystemtransformation/
---
## SpatialReferenceSystemTransformation constructor

Erstellt eine neue Instanz.

```csharp
public SpatialReferenceSystemTransformation(SpatialReferenceSystem sourceSrs, 
    SpatialReferenceSystem targetSrs)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| sourceSrs | SpatialReferenceSystem | Quelle [`SpatialReferenceSystem`](../../spatialreferencesystem/). |
| targetSrs | SpatialReferenceSystem | Ziel [`SpatialReferenceSystem`](../../spatialreferencesystem/). |

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NotSupportedException | Transformation zwischen den angegebenen räumlichen Referenzsystemen wird nicht unterstützt. |
| [TransformationException](../../transformationexception/) | Transformation konnte nicht erstellt werden, weil falsche Parameter im SRS vorliegen. |

### Siehe auch

* class [SpatialReferenceSystem](../../spatialreferencesystem/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)



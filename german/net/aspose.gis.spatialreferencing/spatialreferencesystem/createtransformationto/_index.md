---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "SpatialReferenceSystem‑Methode. Erstellt eine Transformation von diesem SpatialReferenceSystem zu einem anderen SpatialReferenceSystem"
type: docs
weight: 180
url: /de/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Erstellt eine Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Parameter | Typ | Beschreibung |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Ein weiteres `SpatialReferenceSystem`. |

### Rückgabewert

Transformation von diesem `SpatialReferenceSystem` zu einem anderen `SpatialReferenceSystem`.

### Ausnahmen

| Ausnahme | Bedingung |
| --- | --- |
| NotSupportedException | Transformation zwischen diesem `SpatialReferenceSystem` und dem Argument wird nicht unterstützt. Dies kann passieren, weil eine der Projektionen nicht unterstützt wird oder eines der Systeme [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) oder [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/) ist. |
| [TransformationException](../../transformationexception/) | Transformation konnte nicht erstellt werden wegen falscher Parameter im `SpatialReferenceSystem`. |

### Siehe auch

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



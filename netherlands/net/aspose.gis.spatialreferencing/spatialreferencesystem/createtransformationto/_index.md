---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Aspose.GIS voor .NET API-referentie"
description: "SpatialReferenceSystem-methode. Maakt een transformatie van dit SpatialReferenceSystem naar een ander SpatialReferenceSystem."
type: docs
weight: 180
url: /nl/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Maakt transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Parameter | Type | Beschrijving |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Een andere `SpatialReferenceSystem`. |

### Retourwaarde

Transformatie van dit `SpatialReferenceSystem` naar een ander `SpatialReferenceSystem`.

### Uitzonderingen

| uitzondering | conditie |
| --- | --- |
| NotSupportedException | Transformatie tussen dit `SpatialReferenceSystem` en het argument wordt niet ondersteund. Dit kan gebeuren omdat een van de projecties niet wordt ondersteund, of een van de systemen [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) of [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/) is. |
| [TransformationException](../../transformationexception/) | Transformatie kon niet worden aangemaakt vanwege onjuiste parameters binnen `SpatialReferenceSystem`. |

### Zie ook

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



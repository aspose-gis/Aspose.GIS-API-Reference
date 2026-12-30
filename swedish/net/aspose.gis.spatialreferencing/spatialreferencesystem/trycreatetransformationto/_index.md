---
title: "SpatialReferenceSystem.TryCreateTransformationTo"
second_title: "Aspose.GIS för .NET API-referens"
description: "SpatialReferenceSystem-metod. Skapar transformation från detta SpatialReferenceSystem till ett annat SpatialReferenceSystem"
type: docs
weight: 230
url: /sv/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/
---
## SpatialReferenceSystem.TryCreateTransformationTo method

Skapar transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`.

```csharp
public bool TryCreateTransformationTo(SpatialReferenceSystem targetSrs, 
    out SpatialReferenceSystemTransformation value)
```

| Parameter | Typ | Beskrivning |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Ett annat `SpatialReferenceSystem`. |
| värde | SpatialReferenceSystemTransformation& | När den här metoden returnerar `true` innehåller den en transformation; annars innehåller den `null`. |

### Returvärde

Transformation från detta `SpatialReferenceSystem` till ett annat `SpatialReferenceSystem`.

`true` om transformationen skapades framgångsrikt; `false` annars.

### Se även

* method [CreateTransformationTo](../createtransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



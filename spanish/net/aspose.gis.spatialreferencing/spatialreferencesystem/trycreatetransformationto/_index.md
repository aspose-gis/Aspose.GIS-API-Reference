---
title: "SpatialReferenceSystem.TryCreateTransformationTo"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SpatialReferenceSystem. Crea una transformación desde este SpatialReferenceSystem a otro SpatialReferenceSystem"
type: docs
weight: 230
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/
---
## SpatialReferenceSystem.TryCreateTransformationTo method

Crea una transformación de este `SpatialReferenceSystem` a otro `SpatialReferenceSystem`.

```csharp
public bool TryCreateTransformationTo(SpatialReferenceSystem targetSrs, 
    out SpatialReferenceSystemTransformation value)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Otro `SpatialReferenceSystem`. |
| valor | SpatialReferenceSystemTransformation& | Cuando este método devuelve `true`, contiene una transformación; de lo contrario, contiene `null`. |

### Valor devuelto

Transformación desde este `SpatialReferenceSystem` a otro `SpatialReferenceSystem`.

`true` si la transformación se creó correctamente; `false` en caso contrario.

### Ver también

* method [CreateTransformationTo](../createtransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SpatialReferenceSystem. Crea una transformación desde este SpatialReferenceSystem a otro SpatialReferenceSystem"
type: docs
weight: 180
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Crea una transformación de este `SpatialReferenceSystem` a otro `SpatialReferenceSystem`.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Otro `SpatialReferenceSystem`. |

### Valor devuelto

Transformación desde este `SpatialReferenceSystem` a otro `SpatialReferenceSystem`.

### Excepciones

| excepción | condición |
| --- | --- |
| NotSupportedException | La transformación entre este `SpatialReferenceSystem` y el argumento no está soportada. Esto puede ocurrir porque una de las proyecciones no es compatible, o uno de los sistemas es [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) o [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/). |
| [TransformationException](../../transformationexception/) | La transformación no se pudo crear debido a parámetros incorrectos dentro de `SpatialReferenceSystem`. |

### Ver también

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



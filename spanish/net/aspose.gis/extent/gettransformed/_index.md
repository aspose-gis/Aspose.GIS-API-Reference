---
title: "Extent.GetTransformed"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Extent. Devuelve un nuevo extent en el SpatialReferenceSystem especificado que contiene este extent"
type: docs
weight: 150
url: /es/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Devuelve un nuevo extent en el [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) especificado que contiene este extent.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) al que transformar. |

### Valor devuelto

El resultado de transformar este extent al SRS especificado.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| NotSupportedException | La transformación al SRS proporcionado no está soportada. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | La transformación falló. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de esta extensión es `null`. |

### Ver también

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



---
title: "Geometry.Union"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método de Geometry. Une esta geometría y una geometría especificada"
type: docs
weight: 440
url: /es/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

Une esta geometría y una geometría especificada.

```csharp
public IGeometry Union(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría con la que unir. |

### Valor devuelto

Una geometría que representa la unión de esta geometría y un argumento. La geometría resultante contiene el conjunto de puntos que están presentes en esta geometría o en el argumento.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | *other* es null. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



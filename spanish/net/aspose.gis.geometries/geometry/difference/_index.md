---
title: "Geometry.Difference"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Resta una geometría especificada de esta geometría"
type: docs
weight: 180
url: /es/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

Resta una geometría especificada de esta geometría.

```csharp
public IGeometry Difference(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría a restar. |

### Valor devuelto

Una geometría que representa la diferencia entre esta geometría y un argumento. La geometría resultante contiene el conjunto de puntos que están presentes en esta geometría pero no en el argumento.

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



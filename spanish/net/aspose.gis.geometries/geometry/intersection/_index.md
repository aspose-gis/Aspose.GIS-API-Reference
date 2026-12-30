---
title: "Geometry.Intersection"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Construye una intersección entre esta geometría y una geometría especificada"
type: docs
weight: 270
url: /es/net/aspose.gis.geometries/geometry/intersection/
---
## Geometry.Intersection method

Construye una intersección entre esta geometría y una geometría especificada.

```csharp
public IGeometry Intersection(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría con la que calcular la intersección. |

### Valor devuelto

Una geometría que representa la intersección de esta geometría y un argumento. La geometría resultante contiene el conjunto de puntos que están presentes tanto en esta geometría como en el argumento.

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



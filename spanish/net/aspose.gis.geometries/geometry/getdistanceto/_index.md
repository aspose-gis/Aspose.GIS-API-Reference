---
title: "Geometry.GetDistanceTo"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Calcula la distancia mínima entre esta geometría y una geometría especificada"
type: docs
weight: 240
url: /es/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

Calcula la distancia mínima entre esta geometría y una geometría especificada.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría a la que encontrar la distancia. |

### Valor devuelto

Si ambas geometrías no están [`IsEmpty`](../isempty/) - se devuelve la distancia entre los puntos más cercanos de las geometrías. Si al menos una geometría está vacía se devuelve -1.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



---
title: "IGeometry.GetDistanceTo"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IGeometry. Calcula la distancia mínima entre esta geometría y una geometría especificada"
type: docs
weight: 230
url: /es/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de las geometrías no son equivalentes. Puedes usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

### Ver también

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



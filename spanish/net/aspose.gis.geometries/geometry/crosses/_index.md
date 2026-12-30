---
title: "Geometry.Crosses"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Determina si esta geometría y una geometría especificada se cruzan"
type: docs
weight: 170
url: /es/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

Determina si esta geometría y una geometría especificada se cruzan.

```csharp
public bool Crosses(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría "cruza espacialmente" otra geometría. `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si las geometrías se cruzan en términos de la matriz de intersección DE-9IM. Dos geometrías se cruzan entre sí si comparten algunos, pero no todos, los puntos interiores y la dimensión de la intersección es menor que la dimensión de al menos una de las geometrías. Es decir: dos [`LineString`](../../linestring/) se cruzan si forman una letra 'X', un `LineString` y un [`Polygon`](../../polygon/) se cruzan si el `LineString` atraviesa el interior de un `Polygon`. Consulte la especificación OpenGIS Simple Features para obtener más detalles sobre DE-9IM y la relación "spatially crosses".

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



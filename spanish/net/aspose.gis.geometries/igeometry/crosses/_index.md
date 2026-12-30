---
title: "IGeometry.Crosses"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método IGeometry. Determina si esta geometría y una geometría especificada se cruzan"
type: docs
weight: 160
url: /es/net/aspose.gis.geometries/igeometry/crosses/
---
## IGeometry.Crosses method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) de las geometrías no son equivalentes. Puedes usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si las geometrías se cruzan en términos de la matriz de intersección DE-9IM. Dos geometrías se cruzan entre sí si comparten algunos, pero no todos, los puntos interiores y la dimensión de la intersección es menor que la dimensión de al menos una de las geometrías. Es decir: dos [`LineString`](../../linestring/) se cruzan si forman una letra 'X', un `LineString` y un [`Polygon`](../../polygon/) se cruzan si el `LineString` atraviesa el interior de un `Polygon`. Consulte la especificación OpenGIS Simple Features para obtener más detalles sobre DE-9IM y la relación "spatially crosses".

### Ver también

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



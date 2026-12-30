---
title: "Geometry.Touches"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método Geometry. Determina si esta geometría y una geometría especificada se tocan"
type: docs
weight: 430
url: /es/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

Determina si esta geometría y una geometría especificada se tocan.

```csharp
public bool Touches(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría \"espacialmente toca\" otra geometría. `false` de lo contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si las geometrías se tocan entre sí en términos de la matriz de intersección DE-9IM. Dos geometrías se tocan entre sí si tienen al menos un punto de frontera en común, pero ningún punto interior. Es decir: dos [`LineString`](../../linestring/) se tocan entre sí si comparten un extremo, pero no comparten un segmento; dos polígonos se tocan entre sí si comparten parte del anillo exterior o interior, pero sus interiores no se superponen. Este método es equivalente a:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

Consulte la especificación OpenGIS Simple Features para obtener más detalles sobre la matriz DE-9IM y la relación "spatially touches".

### Ver también

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



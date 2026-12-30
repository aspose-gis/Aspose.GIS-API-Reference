---
title: "Geometry.Disjoint"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método de Geometry. Determina si esta geometría está disjunta de una geometría especificada."
type: docs
weight: 190
url: /es/net/aspose.gis.geometries/geometry/disjoint/
---
## Geometry.Disjoint method

Determina si esta geometría está disjunta de una geometría especificada.

```csharp
public bool Disjoint(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría. |

### Valor devuelto

`true` si esta geometría está "espacialmente disjunta" de otra geometría. `false` en caso contrario.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | El argumento es `null`. |
| ArgumentException | Una de las geometrías es inválida de tal manera que la operación no puede completarse. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) de las geometrías no son equivalentes. Puede usar [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) para convertir las geometrías al mismo sistema de referencia espacial. |

## Observaciones

Este método prueba si las geometrías están disjuntas en términos de la matriz de intersección DE-9IM. Básicamente, verifica que dos geometrías no tengan puntos en común. Este método es equivalente a:

```csharp
this.Relate(other, "FF*FF****");
```

Consulte la especificación OpenGIS Simple Features para obtener más detalles sobre DE-9IM.

### Ver también

* method [Intersects](../../igeometry/intersects/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



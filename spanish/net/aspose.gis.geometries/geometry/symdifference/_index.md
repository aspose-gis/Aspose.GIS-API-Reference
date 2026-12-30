---
title: "Geometry.SymDifference"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método de Geometry. Construye una diferencia simétrica entre esta geometría y una geometría especificada"
type: docs
weight: 380
url: /es/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

Construye una diferencia simétrica entre esta geometría y una geometría especificada.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| otro | IGeometry | Una geometría con la que calcular la diferencia simétrica. |

### Valor devuelto

Una geometría que representa la diferencia simétrica de esta geometría y un argumento. La geometría resultante contiene el conjunto de puntos que están presentes en una de las geometrías pero no en ambas.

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



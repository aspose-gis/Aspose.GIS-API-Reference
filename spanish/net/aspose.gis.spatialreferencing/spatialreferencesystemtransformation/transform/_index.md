---
title: "SpatialReferenceSystemTransformation.Transform"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Método SpatialReferenceSystemTransformation. Transforma la geometría del sistema de referencia espacial de origen al sistema de referencia espacial de destino"
type: docs
weight: 40
url: /es/net/aspose.gis.spatialreferencing/spatialreferencesystemtransformation/transform/
---
## SpatialReferenceSystemTransformation.Transform method

Transforma la geometría del sistema de referencia espacial de origen al sistema de referencia espacial de destino.

```csharp
public Geometry Transform(IGeometry geometry)
```

| Parámetro | Tipo | Descripción |
| --- | --- | --- |
| geometría | IGeometry | Geometría a transformar. |

### Valor devuelto

Nueva geometría en el sistema de referencia espacial de destino.

### Excepciones

| excepción | condición |
| --- | --- |
| ArgumentNullException | La geometría es `null`. |
| ArgumentException | Las geometrías [`SpatialReferenceSystem`](../../../aspose.gis.geometries/igeometry/spatialreferencesystem/) no son `null` y no son equivalentes a [`Source`](../source/) |
| [TransformationException](../../transformationexception/) | La transformación falló. |

### Ver también

* class [Geometry](../../../aspose.gis.geometries/geometry/)
* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [SpatialReferenceSystemTransformation](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystemtransformation/)
* assembly [Aspose.GIS](../../../)



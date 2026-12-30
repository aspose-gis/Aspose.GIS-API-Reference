---
title: "Interfaz IGeometryCollection"
second_title: "Referencia de la API de Aspose.GIS para .NET"
description: "Interfaz Aspose.Gis.Geometries.IGeometryCollection. Una IGeometryCollection es una IGeometry que es una colección de una o más geometrías"
type: docs
weight: 2790
url: /es/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

Una `IGeometryCollection` es una [`IGeometry`](../igeometry/) que es una colección de una o más geometrías.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Propiedades

| Nombre | Descripción |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Obtiene el número de geometrías en esta colección. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Obtiene un [`IGeometry`](../igeometry/) en el índice especificado. |

## Métodos

| Nombre | Descripción |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Encuentra un punto que está garantizado que se encuentra en una de las superficies de esta colección. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Obtiene los polígonos representados como líneas de esta geometría. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Obtiene una copia editable de esta geometría. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` predeterminada. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Obtiene una versión aproximada o equivalente sin curvas de esta geometría usando la `tolerance` especificada. |

### Ver también

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



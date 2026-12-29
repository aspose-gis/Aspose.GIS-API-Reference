---
title: "Interface IGeometryCollection"
second_title: "Référence de l'API Aspose.GIS pour .NET"
description: "Interface Aspose.Gis.Geometries.IGeometryCollection. Une IGeometryCollection est une IGeometry qui est une collection d'une ou plusieurs géométries."
type: docs
weight: 2790
url: /fr/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

Un `IGeometryCollection` est un [`IGeometry`](../igeometry/) qui est une collection d'une ou plusieurs géométries.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Propriétés

| Nom | Description |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Obtient le nombre de géométries dans cette collection. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Obtient un [`IGeometry`](../igeometry/) à l'index spécifié. |

## Méthodes

| Nom | Description |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Trouve un point qui est garanti d'être sur l'une des surfaces de cette collection. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Obtient les polygones représentés comme des lignes de cette géométrie. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Obtient une copie modifiable de cette géométrie. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` par défaut. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Obtient une version approximative ou équivalente sans courbe de cette géométrie en utilisant la `tolerance` spécifiée. |

### Voir aussi

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



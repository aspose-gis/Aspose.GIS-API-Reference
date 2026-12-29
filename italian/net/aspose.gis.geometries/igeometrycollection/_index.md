---
title: "Interfaccia IGeometryCollection"
second_title: "Aspose.GIS per .NET Riferimento API"
description: "Interfaccia Aspose.Gis.Geometries.IGeometryCollection. Una IGeometryCollection è una IGeometry che è una collezione di una o più geometrie."
type: docs
weight: 2790
url: /it/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

Una `IGeometryCollection` è una [`IGeometry`](../igeometry/) che è una collezione di una o più geometrie.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Proprietà

| Nome | Descrizione |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Restituisce il numero di geometrie in questa collezione. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Restituisce un [`IGeometry`](../igeometry/) all'indice specificato. |

## Metodi

| Nome | Descrizione |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Trova un punto garantito essere su una delle superfici in questa collezione. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Ottiene i poligoni rappresentati come linee di questa geometria. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Ottiene una copia modificabile di questa geometria. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` predefinita. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Restituisce una versione approssimativa o equivalente senza curve di questa geometria usando la `tolerance` specificata. |

### Vedi anche

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



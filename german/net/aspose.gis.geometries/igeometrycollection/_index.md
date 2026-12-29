---
title: "Schnittstelle IGeometryCollection"
second_title: "Aspose.GIS für .NET API-Referenz"
description: "Aspose.Gis.Geometries.IGeometryCollection Schnittstelle. Eine IGeometryCollection ist ein IGeometry, das eine Sammlung von einer oder mehreren Geometrien darstellt."
type: docs
weight: 2790
url: /de/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

Ein `IGeometryCollection` ist ein [`IGeometry`](../igeometry/), das eine Sammlung von einer oder mehreren Geometrien ist.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Eigenschaften

| Name | Beschreibung |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Gibt die Anzahl der Geometrien in dieser Sammlung zurück. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Gibt ein [`IGeometry`](../igeometry/) am angegebenen Index zurück. |

## Methoden

| Name | Beschreibung |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Findet einen Punkt, der garantiert auf einer der Flächen in dieser Sammlung liegt. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Liefert Polygone, die als Linien dieser Geometrie dargestellt werden. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Liefert eine editierbare Kopie dieser Geometrie. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der Standard‑`tolerance`. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Ermittelt die approximative oder äquivalente nicht‑kurvige Version dieser Geometrie unter Verwendung der angegebenen `tolerance`. |

### Siehe auch

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



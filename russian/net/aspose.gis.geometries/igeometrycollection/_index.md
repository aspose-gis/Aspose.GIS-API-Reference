---
title: "Интерфейс IGeometryCollection"
second_title: "Справочник API Aspose.GIS для .NET"
description: "Интерфейс Aspose.Gis.Geometries.IGeometryCollection. IGeometryCollection представляет собой IGeometry, являющийся коллекцией одной или более геометрий."
type: docs
weight: 2790
url: /ru/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

`IGeometryCollection` — это [`IGeometry`](../igeometry/), представляющий собой коллекцию одной или более геометрий.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Свойства

| Имя | Описание |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Возвращает количество геометрий в этой коллекции. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Возвращает [`IGeometry`](../igeometry/) по указанному индексу. |

## Методы

| Имя | Описание |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Находит точку, гарантированно лежащую на одной из поверхностей этой коллекции. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Получает полигоны, представленные в виде линий этой геометрии. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Получает редактируемую копию этой геометрии. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя значение `tolerance` по умолчанию. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Возвращает приближённую или эквивалентную не‑криволинейную версию этой геометрии, используя указанное значение `tolerance`. |

### См. также

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



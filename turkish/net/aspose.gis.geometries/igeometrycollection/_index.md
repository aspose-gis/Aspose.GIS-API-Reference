---
title: "Arayüz IGeometryCollection"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Aspose.Gis.Geometries.IGeometryCollection arayüzü. Bir IGeometryCollection, bir veya daha fazla geometriden oluşan bir IGeometry'dir."
type: docs
weight: 2790
url: /tr/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

Bir `IGeometryCollection`, bir veya daha fazla geometriden oluşan bir [`IGeometry`](../igeometry/)dir.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Özellikler

| Ad | Açıklama |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Bu koleksiyondaki geometri sayısını alır. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Belirtilen indeksteki bir [`IGeometry`](../igeometry/) alır. |

## Yöntemler

| Ad | Açıklama |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Bu koleksiyondaki yüzeylerden birinde bulunacağı garantili bir nokta bulur. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Bu geometrinin çizgileri olarak temsil edilen çokgenleri alır. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Bu geometrinin düzenlenebilir bir kopyasını alır. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Bu geometrinin varsayılan `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Bu geometrinin belirtilen `tolerance` kullanılarak yaklaşık veya eşdeğer eğri olmayan sürümünü alır. |

### Ayrıca Bakınız

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



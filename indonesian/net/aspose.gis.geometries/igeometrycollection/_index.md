---
title: "Antarmuka IGeometryCollection"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Antarmuka Aspose.Gis.Geometries.IGeometryCollection. Sebuah IGeometryCollection adalah IGeometry yang merupakan koleksi satu atau lebih geometri"
type: docs
weight: 2790
url: /id/net/aspose.gis.geometries/igeometrycollection/
---
## IGeometryCollection interface

Sebuah `IGeometryCollection` adalah [`IGeometry`](../igeometry/) yang merupakan koleksi satu atau lebih geometri.

```csharp
public interface IGeometryCollection : IEnumerable<IGeometry>, IEquatable<IGeometryCollection>, 
    IGeometry
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Count](../../aspose.gis.geometries/igeometrycollection/count/) { get; } | Mendapatkan jumlah geometri dalam koleksi ini. |
| [Item](../../aspose.gis.geometries/igeometrycollection/item/) { get; } | Mendapatkan sebuah [`IGeometry`](../igeometry/) pada indeks yang ditentukan. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [GetPointOnSurface](../../aspose.gis.geometries/igeometrycollection/getpointonsurface/)() | Menemukan titik yang dijamin berada pada salah satu permukaan dalam koleksi ini. |
| [ReplacePolygonsByLines](../../aspose.gis.geometries/igeometrycollection/replacepolygonsbylines/)() | Mendapatkan poligon yang direpresentasikan sebagai garis dari geometri ini. |
| [ToEditable](../../aspose.gis.geometries/igeometrycollection/toeditable/)() | Mendapatkan salinan yang dapat diedit dari geometri ini. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry)() | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default. |
| [ToLinearGeometry](../../aspose.gis.geometries/igeometrycollection/tolineargeometry/#tolineargeometry_1)(double) | Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan. |

### Lihat Juga

* interface [IGeometry](../igeometry/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



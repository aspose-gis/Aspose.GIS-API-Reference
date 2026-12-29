---
title: "LineString.Item"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti LineString. Mendapatkan atau mengatur IPoint pada indeks yang ditentukan"
type: docs
weight: 80
url: /id/net/aspose.gis.geometries/linestring/item/
---
## LineString indexer

Mendapatkan atau mengatur [`IPoint`](../../ipoint/) pada indeks yang ditentukan.

```csharp
public IPoint this[int index] { get; set; }
```

| Parameter | Deskripsi |
| --- | --- |
| indeks | Indeks. |

### Property Value

[`IPoint`](../../ipoint/) tersebut.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Indeks berada di luar jangkauan. |
| ArgumentNullException | Nilainya adalah `null`. |
| ArgumentException | Titik kosong. |
| ArgumentException | `[`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometri ini dan [`SpatialReferenceSystem`](../spatialreferencesystem/) dari argumen keduanya tidak `null` dan tidak sama satu sama lain.` |

### Lihat Juga

* interface [IPoint](../../ipoint/)
* class [LineString](../)
* namespace [Aspose.Gis.Geometries](../../linestring/)
* assembly [Aspose.GIS](../../../)



---
title: "CircularString.Item"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti CircularString. Mendapatkan atau mengatur IPoint pada indeks yang ditentukan"
type: docs
weight: 90
url: /id/net/aspose.gis.geometries/circularstring/item/
---
## CircularString indexer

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
* class [CircularString](../)
* namespace [Aspose.Gis.Geometries](../../circularstring/)
* assembly [Aspose.GIS](../../../)



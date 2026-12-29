---
title: "Antarmuka ICircularString"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Antarmuka Aspose.Gis.Geometries.ICircularString. Sebuah kurva multivertex dengan interpolasi melingkar di antara titik-titik"
type: docs
weight: 2740
url: /id/net/aspose.gis.geometries/icircularstring/
---
## ICircularString interface

Kurva multi-vertex dengan interpolasi melingkar di antara titik-titik.

```csharp
public interface ICircularString : ICurve, IEquatable<ICircularString>, IReadOnlyList<IPoint>
```

## Metode

| Nama | Deskripsi |
| --- | --- |
| [ToEditable](../../aspose.gis.geometries/icircularstring/toeditable/)() | Mendapatkan salinan yang dapat diedit dari geometri ini. |

## Catatan

`CircularString` terdiri dari satu atau lebih segmen busur melingkar yang terhubung ujung ke ujung. Tiga titik pertama menentukan segmen pertama. Titik pertama adalah titik awal busur. Titik kedua adalah titik menengah mana pun pada busur selain titik awal atau akhir. Titik ketiga adalah akhir busur. Busur selanjutnya didefinisikan hanya oleh titik menengah dan titik akhir mereka, karena titik awal secara implisit didefinisikan sebagai titik akhir segmen sebelumnya.

### Lihat Juga

* interface [ICurve](../icurve/)
* interface [IPoint](../ipoint/)
* namespace [Aspose.Gis.Geometries](../../aspose.gis.geometries/)
* assembly [Aspose.GIS](../../)



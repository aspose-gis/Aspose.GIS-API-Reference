---
title: "Kelas Unit"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Aspose.Gis.SpatialReferencing.Unit class. Mewakili unit pengukuran"
type: docs
weight: 4740
url: /id/net/aspose.gis.spatialreferencing/unit/
---
## Unit class

Mewakili satuan pengukuran.

```csharp
public class Unit : IdentifiableObject
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Unit](unit/)(string, double, Identifier) | Buat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| static [Degree](../../aspose.gis.spatialreferencing/unit/degree/) { get; } | Dapatkan Unit yang mewakili derajat. |
| static [Meter](../../aspose.gis.spatialreferencing/unit/meter/) { get; } | Dapatkan Unit yang mewakili meter. |
| static [Radian](../../aspose.gis.spatialreferencing/unit/radian/) { get; } | Dapatkan Unit yang mewakili radian. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Jika pengidentifikasi objek ini adalah pengidentifikasi EPSG - kembalikan kodenya. Jika tidak - kembalikan -1. |
| [Factor](../../aspose.gis.spatialreferencing/unit/factor/) { get; } | Faktor ke meter, jika ini adalah unit panjang, faktor ke radian, jika ini adalah unit sudut. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Pengidentifikasi objek yang dapat diidentifikasi ini. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nama objek ini. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Apply](../../aspose.gis.spatialreferencing/unit/apply/)(double) | Mengonversi argumen ke unit, yang dijelaskan oleh instance ini. |
| [Deapply](../../aspose.gis.spatialreferencing/unit/deapply/)(double) | Mengonversi argumen dari unit, yang dijelaskan oleh instance ini, ke radian atau meter. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |

### Lihat Juga

* class [IdentifiableObject](../identifiableobject/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)



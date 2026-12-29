---
title: "Kelas ProjectedSpatialReferenceSystem"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.SpatialReferencing.ProjectedSpatialReferenceSystem. Projected SRS adalah hasil penerapan proyeksi pada SRS geografis. Sebuah projected SRS dapat berdimensi dua atau tiga. Jika projected SRS berdimensi tiga maka sebenarnya itu adalah SRS komposit yang terdiri dari projected SRS berdimensi dua dan SRS vertikal berdimensi satu."
type: docs
weight: 4670
url: /id/net/aspose.gis.spatialreferencing/projectedspatialreferencesystem/
---
## ProjectedSpatialReferenceSystem class

Projected SRS adalah hasil penerapan proyeksi pada Geographic SRS. Projected SRS dapat berupa dua dimensi atau tiga dimensi. Jika projected SRS tiga dimensi, maka sebenarnya itu adalah SRS gabungan dari Projected SRS dua dimensi dan SRS vertikal satu dimensi.

```csharp
public abstract class ProjectedSpatialReferenceSystem : SpatialReferenceSystem
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/angularunit/) { get; } | Unit, yang digunakan untuk nilai sudut dalam SRS ini dan untuk parameter sudut dari [`Projection`](./projection/). Cocok dengan unit sudut dari [`Base`](./base/). |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Gunakan [`IsCompound`](../spatialreferencesystem/iscompound/) untuk mengetahui apakah konversi memungkinkan. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| [AsProjected](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/asprojected/) { get; } | Kembalikan ini. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/axisesorder/) { get; } | Urutan sumbu dalam SRS ini. Jika SRS ini tidak valid dan memiliki arah sumbu yang salah, Invalid dikembalikan. |
| abstract [Base](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/base/) { get; } | SRS geografis yang diterapkan [`Projection`](./projection/) untuk menghasilkan SRS ini. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/dimensionscount/) { get; } | Mengembalikan jumlah dimensi dalam SRS ini. Untuk projected SRS ini dapat berupa: dua - jika ini adalah projected SRS tunggal. tiga - jika ini adalah SRS komposit, yang terdiri dari satu projected SRS berdimensi dua dan SRS vertikal, yang menambahkan dimensi ketiga. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Jika pengidentifikasi objek ini adalah pengidentifikasi EPSG - kembalikan kodenya. Jika tidak - kembalikan -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Mengembalikan datum geografis dari SRS ini. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasgeographicdatum/) { get; } | Mengembalikan true, karena projected SRS selalu memiliki meridian utama. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/hasprimemeridian/) { get; } | Mengembalikan true, karena projected SRS selalu memiliki meridian utama. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Pengidentifikasi objek yang dapat diidentifikasi ini. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Mengembalikan apakah SRS ini bersifat komposit (gabungan dua SRS). Kombinasi SRS berikut dalam SRS komposit dianggap valid: Geographic SRS + Vertical SRS, dalam kasus ini tipe SRS komposit akan menjadi Geographic. Projected SRS + Vertical SRS, dalam kasus ini tipe SRS komposit akan menjadi Projected. Jika kombinasi SRS berbeda, tipe SRS komposit akan menjadi Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Mengembalikan apakah SRS ini tunggal (bukan gabungan dua SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Sama dengan [`Validate`](../spatialreferencesystem/validate/), tetapi tidak mengembalikan pesan kesalahan. |
| abstract [LinearUnit](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/linearunit/) { get; } | Unit, yang digunakan untuk dimensi linear dalam SRS ini dan untuk parameter linear dari [`Projection`](./projection/). |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nama objek ini. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Mengembalikan meridian utama dari SRS ini. |
| abstract [Projection](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/projection/) { get; } | Proyeksi, yang diterapkan pada [`Base`](./base/) untuk menghasilkan SRS ini. |
| [Type](../../aspose.gis.spatialreferencing/projectedspatialreferencesystem/type/) { get; } | Mengembalikan Projected. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Membuat transformasi dari `SpatialReferenceSystem` ini ke `SpatialReferenceSystem` lain. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Mengembalikan representasi SRS ini sebagai string WKT. String WKT hasil akan sesuai dengan spesifikasi OGC 01-009, biasanya bernama "WKT1". |
| abstract [GetAxis](../../aspose.gis.spatialreferencing/spatialreferencesystem/getaxis/)(int) | Dapatkan [`Axis`](../axis/) yang menggambarkan dimensi. |
| abstract [GetUnit](../../aspose.gis.spatialreferencing/spatialreferencesystem/getunit/)(int) | Dapatkan [`Unit`](../unit/) dari dimensi. |
| virtual [IsEquivalent](../../aspose.gis.spatialreferencing/spatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Mendeteksi apakah SRS ini setara dengan SRS lain. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Membuat transformasi dari `SpatialReferenceSystem` ini ke `SpatialReferenceSystem` lain. |
| abstract [Validate](../../aspose.gis.spatialreferencing/spatialreferencesystem/validate/)(out string) | Tentukan apakah SRS ini valid. |

### Lihat Juga

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)



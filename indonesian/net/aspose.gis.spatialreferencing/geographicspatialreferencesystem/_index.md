---
title: "Kelas GeographicSpatialReferenceSystem"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Aspose.Gis.SpatialReferencing.GeographicSpatialReferenceSystem class. SRS Geografis adalah SRS yang didasarkan pada garis bujur dan lintang. SRS Geografis dapat dua dimensi atau tiga dimensi. Jika SRS geografis tiga dimensi maka sebenarnya itu adalah SRS gabungan dari SRS dua dimensi dan SRS vertikal."
type: docs
weight: 4580
url: /id/net/aspose.gis.spatialreferencing/geographicspatialreferencesystem/
---
## GeographicSpatialReferenceSystem class

Geographic SRS adalah SRS yang berbasis pada longitude dan latitude. Geographic SRS dapat berupa dua dimensi atau tiga dimensi. Jika geographic SRS tiga dimensi, maka sebenarnya itu adalah SRS gabungan dari SRS dua dimensi dan SRS vertikal.

```csharp
public abstract class GeographicSpatialReferenceSystem : SpatialReferenceSystem
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| abstract [AngularUnit](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/angularunit/) { get; } | Unit, yang digunakan untuk dimensi sudut, dalam SRS ini. |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Gunakan [`IsCompound`](../spatialreferencesystem/iscompound/) untuk mengetahui apakah konversi memungkinkan. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| [AsGeographic](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/asgeographic/) { get; } | Mengembalikan ini. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| abstract [AxisesOrder](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/axisesorder/) { get; } | Urutan sumbu dalam SRS ini. Jika SRS ini tidak valid dan memiliki arah sumbu yang salah, Invalid dikembalikan. |
| abstract [DimensionsCount](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/dimensionscount/) { get; } | Mengembalikan jumlah dimensi dalam SRS ini. Untuk SRS geografis ini dapat berupa: dua - jika ini adalah SRS geografis tunggal. tiga - jika ini adalah SRS gabungan, yang terdiri dari satu SRS geografis dua dimensi dan SRS vertikal, yang menambahkan dimensi ketiga. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Jika pengidentifikasi objek ini adalah pengidentifikasi EPSG - kembalikan kodenya. Jika tidak - kembalikan -1. |
| abstract [GeographicDatum](../../aspose.gis.spatialreferencing/spatialreferencesystem/geographicdatum/) { get; } | Mengembalikan datum geografis dari SRS ini. |
| [HasGeographicDatum](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasgeographicdatum/) { get; } | Mengembalikan `true`, karena SRS geografis selalu memiliki meridian utama. |
| [HasPrimeMeridian](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/hasprimemeridian/) { get; } | Mengembalikan `true`, karena SRS geografis selalu memiliki meridian utama. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Pengidentifikasi objek yang dapat diidentifikasi ini. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Mengembalikan apakah SRS ini bersifat komposit (gabungan dua SRS). Kombinasi SRS berikut dalam SRS komposit dianggap valid: Geographic SRS + Vertical SRS, dalam kasus ini tipe SRS komposit akan menjadi Geographic. Projected SRS + Vertical SRS, dalam kasus ini tipe SRS komposit akan menjadi Projected. Jika kombinasi SRS berbeda, tipe SRS komposit akan menjadi Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Mengembalikan apakah SRS ini tunggal (bukan gabungan dua SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Sama dengan [`Validate`](../spatialreferencesystem/validate/), tetapi tidak mengembalikan pesan kesalahan. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nama objek ini. |
| abstract [PrimeMeridian](../../aspose.gis.spatialreferencing/spatialreferencesystem/primemeridian/) { get; } | Mengembalikan meridian utama dari SRS ini. |
| [Type](../../aspose.gis.spatialreferencing/geographicspatialreferencesystem/type/) { get; } | Mengembalikan Geographic. |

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



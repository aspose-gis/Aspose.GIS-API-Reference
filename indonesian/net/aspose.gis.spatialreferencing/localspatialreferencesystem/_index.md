---
title: "Kelas LocalSpatialReferenceSystem"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.SpatialReferencing.LocalSpatialReferenceSystem. SRS lokal mengaitkan koordinat ke suatu objek yang bukan bumi"
type: docs
weight: 4630
url: /id/net/aspose.gis.spatialreferencing/localspatialreferencesystem/
---
## LocalSpatialReferenceSystem class

SRS lokal terkait koordinat ke suatu objek, bukan bumi.

```csharp
public class LocalSpatialReferenceSystem : SpatialReferenceSystem
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| virtual [AsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/ascompound/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`CompoundSpatialReferenceSystem`](../compoundspatialreferencesystem/). Gunakan [`IsCompound`](../spatialreferencesystem/iscompound/) untuk mengetahui apakah konversi memungkinkan. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| virtual [AsGeographic](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeographic/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| override [AsLocal](../../aspose.gis.spatialreferencing/localspatialreferencesystem/aslocal/) { get; } | Kembalikan ini. |
| virtual [AsProjected](../../aspose.gis.spatialreferencing/spatialreferencesystem/asprojected/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/localspatialreferencesystem/dimensionscount/) { get; } | Jumlah dimensi dalam SRS ini. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Jika pengidentifikasi objek ini adalah pengidentifikasi EPSG - kembalikan kodenya. Jika tidak - kembalikan -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/geographicdatum/) { get; } | Melempar InvalidOperationException, karena SRS Lokal tidak memiliki datum geografis. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasgeographicdatum/) { get; } | Mengembalikan `false`, karena SRS Lokal tidak memiliki datum geografis. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/hasprimemeridian/) { get; } | Mengembalikan `false`, karena SRS Lokal tidak memiliki meridian utama. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Pengidentifikasi objek yang dapat diidentifikasi ini. |
| virtual [IsCompound](../../aspose.gis.spatialreferencing/spatialreferencesystem/iscompound/) { get; } | Mengembalikan apakah SRS ini bersifat komposit (gabungan dua SRS). Kombinasi SRS berikut dalam SRS komposit dianggap valid: Geographic SRS + Vertical SRS, dalam kasus ini tipe SRS komposit akan menjadi Geographic. Projected SRS + Vertical SRS, dalam kasus ini tipe SRS komposit akan menjadi Projected. Jika kombinasi SRS berbeda, tipe SRS komposit akan menjadi Unknown. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Mengembalikan apakah SRS ini tunggal (bukan gabungan dua SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Sama dengan [`Validate`](../spatialreferencesystem/validate/), tetapi tidak mengembalikan pesan kesalahan. |
| [LocalDatum](../../aspose.gis.spatialreferencing/localspatialreferencesystem/localdatum/) { get; } | Datum, yang menggambarkan metode pengukuran. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nama objek ini. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/localspatialreferencesystem/primemeridian/) { get; } | Melempar InvalidOperationException, karena SRS Lokal tidak memiliki meridian utama. |
| override [Type](../../aspose.gis.spatialreferencing/localspatialreferencesystem/type/) { get; } | Kembalikan Lokal. |
| [Unit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/unit/) { get; } | Unit dari SRS ini. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Membuat transformasi dari `SpatialReferenceSystem` ini ke `SpatialReferenceSystem` lain. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Mengembalikan representasi SRS ini sebagai string WKT. String WKT hasil akan sesuai dengan spesifikasi OGC 01-009, biasanya bernama "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getaxis/)(int) | Dapatkan [`Axis`](../axis/) yang menggambarkan dimensi. |
| override [GetUnit](../../aspose.gis.spatialreferencing/localspatialreferencesystem/getunit/)(int) | Dapatkan [`Unit`](./unit/) dari dimensi. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/localspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Mendeteksi apakah SRS ini setara dengan SRS lain. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Membuat transformasi dari `SpatialReferenceSystem` ini ke `SpatialReferenceSystem` lain. |
| override [Validate](../../aspose.gis.spatialreferencing/localspatialreferencesystem/validate/)(out string) | Menentukan apakah SRS ini valid. Lihat [`Validate`](../spatialreferencesystem/validate/) untuk deskripsi validitas. |

### Lihat Juga

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)



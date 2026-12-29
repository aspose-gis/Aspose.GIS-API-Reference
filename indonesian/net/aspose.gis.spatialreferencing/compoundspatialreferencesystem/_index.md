---
title: "Kelas CompoundSpatialReferenceSystem"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.SpatialReferencing.CompoundSpatialReferenceSystem. Compound SRS menggabungkan dua SRS dasar yang tidak dapat berupa komposit."
type: docs
weight: 4510
url: /id/net/aspose.gis.spatialreferencing/compoundspatialreferencesystem/
---
## CompoundSpatialReferenceSystem class

SRS gabungan menggabungkan dua SRS dasar, yang tidak satupun dapat berupa gabungan.

```csharp
public class CompoundSpatialReferenceSystem : SpatialReferenceSystem
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| override [AsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/ascompound/) { get; } | Kembalikan ini. |
| virtual [AsGeocentric](../../aspose.gis.spatialreferencing/spatialreferencesystem/asgeocentric/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| override [AsGeographic](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asgeographic/) { get; } | Kembalikan representasi geografis dari SRS ini. Jika compound SRS ini memang mewakili geographic SRS, hasilnya akan menjadi geographic SRS tiga dimensi (dengan dimensi longitude, latitude, tinggi). Jika tidak, pengecualian akan dilemparkan. |
| virtual [AsLocal](../../aspose.gis.spatialreferencing/spatialreferencesystem/aslocal/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| override [AsProjected](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/asprojected/) { get; } | Kembalikan representasi proyeksi dari SRS ini. Jika compound SRS ini memang mewakili projected SRS, hasilnya akan menjadi projected SRS tiga dimensi (dengan dimensi X, Y, tinggi). Jika tidak, pengecualian akan dilemparkan. |
| virtual [AsVertical](../../aspose.gis.spatialreferencing/spatialreferencesystem/asvertical/) { get; } | Mengembalikan SRS ini yang dikonversi ke [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/). Gunakan [`Type`](../spatialreferencesystem/type/) untuk mengetahui apakah konversi memungkinkan. |
| override [DimensionsCount](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/dimensionscount/) { get; } | Jumlah dimensi. Untuk compound SRS, ini adalah jumlah dimensi dari SRS dasar. |
| [EpsgCode](../../aspose.gis.spatialreferencing/identifiableobject/epsgcode/) { get; } | Jika pengidentifikasi objek ini adalah pengidentifikasi EPSG - kembalikan kodenya. Jika tidak - kembalikan -1. |
| override [GeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/geographicdatum/) { get; } | Kembalikan datum geografis dari SRS ini. Jika baik [`Head`](./head/) maupun [`Tail`](./tail/) memiliki datum geografis - kembalikan datum geografis dari head. |
| override [HasGeographicDatum](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasgeographicdatum/) { get; } | Compound SRS memiliki datum geografis jika salah satu SRS dasar memiliki datum geografis. |
| override [HasPrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/hasprimemeridian/) { get; } | Compound SRS memiliki meridian utama jika salah satu SRS dasar memiliki meridian utama. |
| [Head](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/head/) { get; } | SRS dasar pertama. |
| [Identifier](../../aspose.gis.spatialreferencing/identifiableobject/identifier/) { get; } | Pengidentifikasi objek yang dapat diidentifikasi ini. |
| override [IsCompound](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/iscompound/) { get; } | Mengembalikan `true`. |
| [IsSingle](../../aspose.gis.spatialreferencing/spatialreferencesystem/issingle/) { get; } | Mengembalikan apakah SRS ini tunggal (bukan gabungan dua SRS). |
| [IsValid](../../aspose.gis.spatialreferencing/spatialreferencesystem/isvalid/) { get; } | Sama dengan [`Validate`](../spatialreferencesystem/validate/), tetapi tidak mengembalikan pesan kesalahan. |
| [Name](../../aspose.gis.spatialreferencing/identifiableobject/name/) { get; } | Nama objek ini. |
| override [PrimeMeridian](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/primemeridian/) { get; } | Kembalikan meridian utama dari SRS ini. Jika baik [`Head`](./head/) maupun [`Tail`](./tail/) memiliki meridian utama - kembalikan meridian utama dari head. |
| [Tail](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/tail/) { get; } | SRS dasar kedua. |
| override [Type](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/type/) { get; } | Tipe dari Compound SRS ini. Bisa berupa Geographic jika Compound SRS ini merupakan kombinasi geographic dan vertical SRS, atau Projected jika Compound SRS ini merupakan kombinasi projected dan vertical SRS. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [CreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/)(SpatialReferenceSystem) | Membuat transformasi dari `SpatialReferenceSystem` ini ke `SpatialReferenceSystem` lain. |
| [ExportToWkt](../../aspose.gis.spatialreferencing/spatialreferencesystem/exporttowkt/)() | Mengembalikan representasi SRS ini sebagai string WKT. String WKT hasil akan sesuai dengan spesifikasi OGC 01-009, biasanya bernama "WKT1". |
| override [GetAxis](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getaxis/)(int) | Dapatkan [`Axis`](../axis/) yang menggambarkan dimensi. |
| override [GetUnit](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/getunit/)(int) | Dapatkan [`Unit`](../unit/) dari dimensi. |
| override [IsEquivalent](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/isequivalent/)(SpatialReferenceSystem) | Mendeteksi apakah SRS ini setara dengan SRS lain. |
| override [ToString](../../aspose.gis.spatialreferencing/identifiableobject/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [TryCreateTransformationTo](../../aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/)(SpatialReferenceSystem, out SpatialReferenceSystemTransformation) | Membuat transformasi dari `SpatialReferenceSystem` ini ke `SpatialReferenceSystem` lain. |
| override [Validate](../../aspose.gis.spatialreferencing/compoundspatialreferencesystem/validate/)(out string) | Menentukan apakah SRS ini valid. Lihat [`Validate`](../spatialreferencesystem/validate/) untuk deskripsi validitas. |

### Lihat Juga

* class [SpatialReferenceSystem](../spatialreferencesystem/)
* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)



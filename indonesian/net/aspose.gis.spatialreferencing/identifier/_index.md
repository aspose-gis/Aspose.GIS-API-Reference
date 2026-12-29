---
title: "Kelas Identifier"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.SpatialReferencing.Identifier. Mewakili sebuah identifier, referensi ke deskripsi eksternal sebuah objek. Jika Anda membuat SRS dari WKT, Identifier sesuai dengan kata kunci AUTHORITY."
type: docs
weight: 4610
url: /id/net/aspose.gis.spatialreferencing/identifier/
---
## Identifier class

Mewakili sebuah identifier - referensi ke deskripsi eksternal sebuah objek. Jika Anda membuat SRS dari WKT, `Identifier` sesuai dengan kata kunci "AUTHORITY".

```csharp
public class Identifier : IEquatable<Identifier>
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Identifier](identifier/)(string, string) | Buat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [AuthorityName](../../aspose.gis.spatialreferencing/identifier/authorityname/) { get; } | Nama otoritas, yang memberikan sebuah [`AuthorityUniqueIdentifier`](./authorityuniqueidentifier/). |
| [AuthorityUniqueIdentifier](../../aspose.gis.spatialreferencing/identifier/authorityuniqueidentifier/) { get; } | Cara unik untuk merepresentasikan sebuah objek dalam sebuah [`AuthorityName`](./authorityname/). |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [Epsg](../../aspose.gis.spatialreferencing/identifier/epsg/)(int) | Membuat Identifier baru yang mewakili identifier EPSG dengan kode *epsgCode*. |
| [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals)(Identifier) | Menunjukkan apakah objek saat ini sama dengan objek lain dari tipe yang sama. |
| override [Equals](../../aspose.gis.spatialreferencing/identifier/equals/#equals_1)(object) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| [GetEpsgCode](../../aspose.gis.spatialreferencing/identifier/getepsgcode/)() | Jika objek ini mewakili identifier EPSG yang valid (mis. - nama otoritas adalah "EPSG" dan identifier unik otoritas adalah bilangan bulat) - kembalikan itu. Jika tidak - kembalikan -1. |
| override [GetHashCode](../../aspose.gis.spatialreferencing/identifier/gethashcode/)() | Berfungsi sebagai fungsi hash default. |
| [operator ==](../../aspose.gis.spatialreferencing/identifier/op_equality/) | Mengimplementasikan operator ==. |
| [operator !=](../../aspose.gis.spatialreferencing/identifier/op_inequality/) | Mengimplementasikan operator !=. |

## Contoh

Sistem referensi spasial WGS 84 memiliki kode EPSG 4326, jadi mungkin berisi pengidentifikasi:

```csharp
new  {  = "EPSG",  = 4326 };
```

Elipsoid WGS 84 memiliki kode EPSG 7030, dan mungkin berisi pengidentifikasi:

```csharp
new  {  = "EPSG",  = 7030 };
```

### Lihat Juga

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)



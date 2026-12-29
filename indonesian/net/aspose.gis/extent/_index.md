---
title: "Kelas Extent"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Extent. Kotak pembatas spasial dua dimensi"
type: docs
weight: 1610
url: /id/net/aspose.gis/extent/
---
## Extent class

Kotak pembatas spasial dua dimensi.

```csharp
public class Extent : IEquatable<Extent>
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [Extent](extent/#constructor)() | Membuat instance baru. |
| [Extent](extent/#constructor_1)(SpatialReferenceSystem) | Membuat instance baru. |
| [Extent](extent/#constructor_2)(double, double, double, double, SpatialReferenceSystem) | Membuat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Center](../../aspose.gis/extent/center/) { get; } | Pusat dari extent. |
| [Height](../../aspose.gis/extent/height/) { get; } | Tinggi dari extent. |
| [IsValid](../../aspose.gis/extent/isvalid/) { get; } | Menentukan apakah `Extent` ini valid. |
| [SpatialReferenceSystem](../../aspose.gis/extent/spatialreferencesystem/) { get; set; } | [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) yang terkait dengan extent ini. Dapat berupa `null` jika [`SpatialReferenceSystem`](./spatialreferencesystem/) tidak diketahui. Gunakan [`GetTransformed`](./gettransformed/) untuk mengubah extent antara sistem referensi spasial yang berbeda. |
| [Width](../../aspose.gis/extent/width/) { get; } | Lebar ekstensi. |
| [XMax](../../aspose.gis/extent/xmax/) { get; set; } | Nilai maksimum dari koordinat X. |
| [XMin](../../aspose.gis/extent/xmin/) { get; set; } | Nilai minimum dari koordinat X. |
| [YMax](../../aspose.gis/extent/ymax/) { get; set; } | Nilai maksimum dari koordinat Y. |
| [YMin](../../aspose.gis/extent/ymin/) { get; set; } | Nilai minimum dari koordinat Y. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Clone](../../aspose.gis/extent/clone/)() | Mengkloning instance ini. |
| [Contains](../../aspose.gis/extent/contains/#contains)(Extent) | Menentukan apakah ekstensi ini berisi argumen. |
| [Contains](../../aspose.gis/extent/contains/#contains_1)(IGeometry) | Menentukan apakah ekstensi ini berisi argumen. |
| [Contains](../../aspose.gis/extent/contains/#contains_2)(double, double) | Menentukan apakah ekstensi ini berisi koordinat yang didefinisikan oleh argumen. |
| [Equals](../../aspose.gis/extent/equals/#equals)(Extent) | Menunjukkan apakah objek saat ini sama dengan objek lain dari tipe yang sama. |
| override [Equals](../../aspose.gis/extent/equals/#equals_1)(object) | Menentukan apakah objek yang ditentukan sama dengan objek saat ini. |
| override [GetHashCode](../../aspose.gis/extent/gethashcode/)() | Berfungsi sebagai fungsi hash default. |
| [GetTransformed](../../aspose.gis/extent/gettransformed/)(SpatialReferenceSystem) | Mengembalikan ekstensi baru dalam [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) yang ditentukan yang berisi ekstensi ini. |
| [Grow](../../aspose.gis/extent/grow/#grow)(Extent) | Memperluas ekstensi ini sehingga mencakup argumen. |
| [Grow](../../aspose.gis/extent/grow/#grow_1)(double, double) | Memperluas ekstensi ini sehingga mencakup titik yang ditentukan. |
| [GrowX](../../aspose.gis/extent/growx/)(double) | Memperluas ekstensi ini sepanjang sumbu X sehingga mencakup nilai yang ditentukan. |
| [GrowY](../../aspose.gis/extent/growy/)(double) | Memperluas ekstensi ini sepanjang sumbu Y sehingga mencakup nilai yang ditentukan. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects)(Extent) | Menentukan apakah ekstensi ini berpotongan dengan argumen. |
| [Intersects](../../aspose.gis/extent/intersects/#intersects_1)(IGeometry) | Menentukan apakah ekstensi ini berpotongan dengan argumen. |
| [Normalize](../../aspose.gis/extent/normalize/)() | Menukar [`XMin`](./xmin/) dengan [`XMax`](./xmax/) jika [`Width`](./width/) negatif dan [`YMin`](./ymin/) dengan [`YMax`](./ymax/) jika [`Height`](./height/) negatif. |
| [ToPolygon](../../aspose.gis/extent/topolygon/)() | Mengonversi ekstensi ini menjadi poligon persegi panjang yang merepresentasikannya. |
| override [ToString](../../aspose.gis/extent/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [operator ==](../../aspose.gis/extent/op_equality/) | Mengimplementasikan operator '=='. |
| [operator !=](../../aspose.gis/extent/op_inequality/) | Mengimplementasikan operator '!='. |

### Lihat Juga

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



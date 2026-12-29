---
title: "Kelas PrecisionModel"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.PrecisionModel. PrecisionModel menentukan sejumlah digit signifikan dalam sebuah koordinat"
type: docs
weight: 3700
url: /id/net/aspose.gis/precisionmodel/
---
## PrecisionModel class

`PrecisionModel` menentukan sejumlah digit signifikan dalam sebuah koordinat.

```csharp
public abstract class PrecisionModel : IEquatable<PrecisionModel>
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| static [Exact](../../aspose.gis/precisionmodel/exact/) { get; } | Mengembalikan model presisi eksak. Menurut model presisi eksak, semua digit dalam nilai double adalah signifikan. |
| [IsExact](../../aspose.gis/precisionmodel/isexact/) { get; } | Mendapatkan nilai yang menunjukkan apakah model presisi ini eksak. |
| [IsRounding](../../aspose.gis/precisionmodel/isrounding/) { get; } | Mendapatkan nilai yang menunjukkan apakah model presisi ini melakukan pembulatan. |
| abstract [SignificantDigits](../../aspose.gis/precisionmodel/significantdigits/) { get; } | Mendapatkan jumlah digit signifikan dalam model presisi jika model tersebut melakukan pembulatan. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [Rounding](../../aspose.gis/precisionmodel/rounding/)(int) | Mengembalikan model presisi pembulatan. Menurut model presisi pembulatan, hanya sejumlah terbatas digit yang signifikan. |
| override [Equals](../../aspose.gis/precisionmodel/equals/#equals_1)(object) | Menunjukkan apakah objek saat ini sama dengan objek lain dari tipe yang sama. |
| [Equals](../../aspose.gis/precisionmodel/equals/#equals)(PrecisionModel) | Menunjukkan apakah objek saat ini sama dengan objek lain dari tipe yang sama. |
| override [GetHashCode](../../aspose.gis/precisionmodel/gethashcode/)() | Berfungsi sebagai fungsi hash default. |
| [operator ==](../../aspose.gis/precisionmodel/op_equality/) | Mengimplementasikan operator ==. |
| [operator !=](../../aspose.gis/precisionmodel/op_inequality/) | Mengimplementasikan operator !=. |

## Catatan

Ada dua tipe PrecisionModel: Eksak `PrecisionModel` (semua digit signifikan); Dibulatkan `PrecisionModel` (sejumlah digit signifikan). Sebuah `PrecisionModel` dapat diatur ke [`VectorLayer`](../vectorlayer/) melalui [`DriverOptions`](../driveroptions/) untuk membulatkan koordinat saat menulis atau membaca geometri.

### Lihat Juga

* property [XYPrecisionModel](../driveroptions/xyprecisionmodel/)
* property [ZPrecisionModel](../driveroptions/zprecisionmodel/)
* property [MPrecisionModel](../driveroptions/mprecisionmodel/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



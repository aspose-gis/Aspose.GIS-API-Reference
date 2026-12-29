---
title: "Kelas NumericFormat"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.NumericFormat. NumericFormat digunakan untuk memformat tipe numerik umum dalam teks"
type: docs
weight: 3440
url: /id/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` digunakan untuk memformat tipe numerik umum dalam teks.

```csharp
public abstract class NumericFormat
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | Mengonversi dan berusaha memastikan bahwa nilai numerik yang dikonversi menjadi string dapat diparsing kembali menjadi nilai numerik yang sama. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | Mengonversi angka menjadi teks titik tetap tanpa notasi ilmiah. |
| static [General](../../aspose.gis/numericformat/general/)(int) | Mengonversi angka ke notasi yang lebih ringkas, baik titik tetap maupun ilmiah, tergantung pada tipe angka dan apakah ada spesifikasi presisi. Disarankan untuk digunakan. |

## Catatan

Ada tiga tipe `NumericFormat`: General - notasi titik tetap atau ilmiah. Beberapa digit signifikan. RoundTrip - notasi titik tetap atau ilmiah. Jumlah maksimum digit signifikan. Flat - notasi titik tetap. Beberapa digit signifikan. Sebuah `NumericFormat` dapat diatur ke [`IGeometry`](../../aspose.gis.geometries/igeometry/) via [`AsText`](../../aspose.gis.geometries/igeometry/astext/) untuk menentukan format numerik saat menerjemahkan geometri ke representasi Well-Known Text (WKT)nya.

### Lihat Juga

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



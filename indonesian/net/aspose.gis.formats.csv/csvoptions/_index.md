---
title: "Kelas CsvOptions"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Formats.Csv.CsvOptions. Opsi khusus driver untuk format CSV."
type: docs
weight: 1700
url: /id/net/aspose.gis.formats.csv/csvoptions/
---
## CsvOptions class

Opsi khusus driver untuk format CSV.

```csharp
public class CsvOptions : DriverOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [CsvOptions](csvoptions/)() | Buat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Menentukan apakah menutup LinearRing yang tidak tertutup dalam setiap geometri. Nilai default `false`. |
| [ColumnM](../../aspose.gis.formats.csv/csvoptions/columnm/) { get; set; } | Mendapatkan atau mengatur nama kolom yang berisi nilai koordinat M. Defaultnya adalah `null`. |
| [ColumnWkt](../../aspose.gis.formats.csv/csvoptions/columnwkt/) { get; set; } | Mendapatkan atau mengatur nama kolom yang berisi Well-Known Text untuk merepresentasikan geometri. Defaultnya adalah `null`. |
| [ColumnX](../../aspose.gis.formats.csv/csvoptions/columnx/) { get; set; } | Mendapatkan atau mengatur nama kolom yang berisi nilai koordinat X. Defaultnya adalah `null`. |
| [ColumnY](../../aspose.gis.formats.csv/csvoptions/columny/) { get; set; } | Mendapatkan atau mengatur nama kolom yang berisi nilai koordinat Y. Defaultnya adalah `null`. |
| [ColumnZ](../../aspose.gis.formats.csv/csvoptions/columnz/) { get; set; } | Mendapatkan atau mengatur nama kolom yang berisi nilai koordinat Z. Defaultnya adalah `null`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Menentukan apakah menambahkan titik baru di tengah setiap segmen geometri. Nilai default `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Menentukan apakah menghapus titik-titik dekat dalam setiap geometri. Nilai default `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Menentukan jarak untuk [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Nilai default `0`. |
| [Delimiter](../../aspose.gis.formats.csv/csvoptions/delimiter/) { get; set; } | Mendapatkan atau mengatur karakter yang digunakan sebagai pemisah untuk memisahkan nilai. Defaultnya adalah ','. |
| [DoubleQuoteEscape](../../aspose.gis.formats.csv/csvoptions/doublequoteescape/) { get; set; } | Mendapatkan atau mengatur karakter yang digunakan sebagai huruf escape untuk tanda kutip ganda. Defaultnya adalah '\"'. |
| [HasAttributeNames](../../aspose.gis.formats.csv/csvoptions/hasattributenames/) { get; set; } | Menentukan apakah baris header dengan nama atribut ada. Defaultnya adalah `true`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Toleransi yang digunakan untuk melinierkan geometri kurva. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat M ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Menentukan apakah menghapus titik yang berada pada segmen yang sama dalam setiap geometri. Nilai default `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Menentukan jarak untuk [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Nilai default `0`. |
| [StartLineNumber](../../aspose.gis.formats.csv/csvoptions/startlinenumber/) { get; set; } | Mendapatkan atau mengatur nomor baris berbasis nol yang akan menjadi pertama saat membaca data. Defaultnya adalah 0. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Menentukan apakah geometri harus divalidasi ketika ditambahkan ke lapisan. Jika disetel ke `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) dipanggil untuk setiap geometri saat ditambahkan ke lapisan, dan jika validasi gagal ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) adalah `false`), [`GisException`](../../aspose.gis/gisexception/) dilempar. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Menentukan apakah transformasi poligon atau multipoligon menjadi linestring diizinkan. Nilai default `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat X dan Y ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat Z ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Lihat Juga

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Csv](../../aspose.gis.formats.csv/)
* assembly [Aspose.GIS](../../)



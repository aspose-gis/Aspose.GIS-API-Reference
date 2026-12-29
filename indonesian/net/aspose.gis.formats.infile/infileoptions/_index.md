---
title: "Kelas InFileOptions"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Formats.InFile.InFileOptions. Opsi khusus driver untuk lapisan InFile"
type: docs
weight: 2000
url: /id/net/aspose.gis.formats.infile/infileoptions/
---
## InFileOptions class

Opsi khusus driver untuk lapisan InFile.

```csharp
public class InFileOptions : DriverOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [InFileOptions](infileoptions/)() | Buat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.infile/infileoptions/arrayasstring/) { get; set; } | Apakah akan mengekspos array JSon berisi string, integer, atau real sebagai string. |
| [AttributesSkip](../../aspose.gis.formats.infile/infileoptions/attributesskip/) { get; set; } | mengontrol terjemahan atribut: ya - lewati semua atribut |
| [AutoId](../../aspose.gis.formats.infile/infileoptions/autoid/) { get; set; } | Buat id secara otomatis |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Menentukan apakah menutup LinearRing yang tidak tertutup dalam setiap geometri. Nilai default `false`. |
| [CountOfFeatureInPart](../../aspose.gis.formats.infile/infileoptions/countoffeatureinpart/) { get; set; } | Jumlah maksimum fitur di setiap bagian file |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Menentukan apakah menambahkan titik baru di tengah setiap segmen geometri. Nilai default `false`. |
| [DateAsString](../../aspose.gis.formats.infile/infileoptions/dateasstring/) { get; set; } | Apakah akan mengekspos tanggal/waktu/date-time JSon sebagai string. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Menentukan apakah menghapus titik-titik dekat dalam setiap geometri. Nilai default `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Menentukan jarak untuk [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Nilai default `0`. |
| [GeometryAsCollection](../../aspose.gis.formats.infile/infileoptions/geometryascollection/) { get; set; } | mengontrol terjemahan geometri: ya - bungkus geometri dengan tipe GeometryCollection |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Toleransi yang digunakan untuk melinierkan geometri kurva. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat M ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.infile/infileoptions/nestedpropertiesseparator/) { get; set; } | Mendapatkan atau mengatur string yang digunakan untuk memisahkan komponen atribut bersarang. Nilai default adalah "_". |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Menentukan apakah menghapus titik yang berada pada segmen yang sama dalam setiap geometri. Nilai default `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Menentukan jarak untuk [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Nilai default `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Menentukan apakah geometri harus divalidasi ketika ditambahkan ke lapisan. Jika disetel ke `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) dipanggil untuk setiap geometri saat ditambahkan ke lapisan, dan jika validasi gagal ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) adalah `false`), [`GisException`](../../aspose.gis/gisexception/) dilempar. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Menentukan apakah transformasi poligon atau multipoligon menjadi linestring diizinkan. Nilai default `false`. |
| [WriteUnsetAttribute](../../aspose.gis.formats.infile/infileoptions/writeunsetattribute/) { get; set; } | Apakah menulis atribut yang belum diatur dengan menambahkan nilai 'null' |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat X dan Y ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat Z ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Lihat Juga

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.InFile](../../aspose.gis.formats.infile/)
* assembly [Aspose.GIS](../../)



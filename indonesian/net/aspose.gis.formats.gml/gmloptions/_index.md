---
title: "Kelas GmlOptions"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Formats.Gml.GmlOptions. Opsi khusus driver untuk format GML"
type: docs
weight: 1960
url: /id/net/aspose.gis.formats.gml/gmloptions/
---
## GmlOptions class

Opsi khusus driver untuk format GML.

```csharp
public class GmlOptions : DriverOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [GmlOptions](gmloptions/)() | Buat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Menentukan apakah menutup LinearRing yang tidak tertutup dalam setiap geometri. Nilai default `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Menentukan apakah menambahkan titik baru di tengah setiap segmen geometri. Nilai default `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Menentukan apakah menghapus titik-titik dekat dalam setiap geometri. Nilai default `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Menentukan jarak untuk [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Nilai default `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Toleransi yang digunakan untuk melinierkan geometri kurva. |
| [LoadSchemasFromInternet](../../aspose.gis.formats.gml/gmloptions/loadschemasfrominternet/) { get; set; } | Menentukan apakah Aspose.GIS diizinkan memuat skema XML dari Internet. Jika disetel ke `false`, skema dengan URI absolut yang tidak dimulai dengan 'file://' tidak akan dimuat. Defaultnya adalah `false`. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat M ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [NestedPropertiesSeparator](../../aspose.gis.formats.gml/gmloptions/nestedpropertiesseparator/) { get; set; } | Mendapatkan atau mengatur string yang digunakan untuk memisahkan komponen atribut bersarang. Nilai default adalah "_". |
| [RestoreSchema](../../aspose.gis.formats.gml/gmloptions/restoreschema/) { get; set; } | Menentukan apakah Aspose.GIS diizinkan untuk mengurai atribut dalam file Gml yang skema XML-nya hilang atau tidak dapat dimuat. Jika disetel ke `true`, pembaca Aspose.GIS tidak memerlukan keberadaan Skema XML. Defaultnya adalah `false`. |
| [SchemaLocation](../../aspose.gis.formats.gml/gmloptions/schemalocation/) { get; set; } | Daftar pasangan URI yang dipisahkan oleh spasi. URI pertama dalam setiap pasangan adalah URI dari namespace, URI kedua adalah Path ke skema XML dari namespace tersebut. Jika disetel ke `null`, [`GmlDriver`](../gmldriver/) akan mencoba membaca schemaLocation dari elemen root dokumen. Defaultnya adalah `null`. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Menentukan apakah menghapus titik yang berada pada segmen yang sama dalam setiap geometri. Nilai default `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Menentukan jarak untuk [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Nilai default `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Menentukan apakah geometri harus divalidasi ketika ditambahkan ke lapisan. Jika disetel ke `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) dipanggil untuk setiap geometri saat ditambahkan ke lapisan, dan jika validasi gagal ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) adalah `false`), [`GisException`](../../aspose.gis/gisexception/) dilempar. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Menentukan apakah transformasi poligon atau multipoligon menjadi linestring diizinkan. Nilai default `false`. |
| [XmlResolver](../../aspose.gis.formats.gml/gmloptions/xmlresolver/) { get; set; } | Sebuah [`XmlResolver`](./xmlresolver/) yang digunakan untuk menyelesaikan sumber daya eksternal. Defaultnya adalah XmlUrlResolver. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat X dan Y ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat Z ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Lihat Juga

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.Gml](../../aspose.gis.formats.gml/)
* assembly [Aspose.GIS](../../)



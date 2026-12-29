---
title: "Kelas GeoJsonOptions"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Formats.GeoJson.GeoJsonOptions. Opsi khusus driver untuk format GeoJSON"
type: docs
weight: 1900
url: /id/net/aspose.gis.formats.geojson/geojsonoptions/
---
## GeoJsonOptions class

Opsi khusus driver untuk format GeoJSON.

```csharp
public class GeoJsonOptions : DriverOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [GeoJsonOptions](geojsonoptions/)() | Buat instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [ArrayAsString](../../aspose.gis.formats.geojson/geojsonoptions/arrayasstring/) { get; set; } | Apakah akan mengekspos array JSon berisi string, integer, atau real sebagai string. |
| [AttributesSkip](../../aspose.gis.formats.geojson/geojsonoptions/attributesskip/) { get; set; } | mengontrol terjemahan atribut: ya - lewati semua atribut |
| [AutoId](../../aspose.gis.formats.geojson/geojsonoptions/autoid/) { get; set; } | Buat id secara otomatis |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Menentukan apakah menutup LinearRing yang tidak tertutup dalam setiap geometri. Nilai default `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Menentukan apakah menambahkan titik baru di tengah setiap segmen geometri. Nilai default `false`. |
| [DateAsString](../../aspose.gis.formats.geojson/geojsonoptions/dateasstring/) { get; set; } | Apakah akan mengekspos tanggal/waktu/date-time JSon sebagai string. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Menentukan apakah menghapus titik-titik dekat dalam setiap geometri. Nilai default `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Menentukan jarak untuk [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Nilai default `0`. |
| [Description](../../aspose.gis.formats.geojson/geojsonoptions/description/) { get; set; } | Deskripsi pada tingkat koleksi fitur (untuk pembuatan lapisan) |
| [GeometryAsCollection](../../aspose.gis.formats.geojson/geojsonoptions/geometryascollection/) { get; set; } | mengontrol terjemahan geometri: ya - bungkus geometri dengan tipe GeometryCollection |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Toleransi yang digunakan untuk melinierkan geometri kurva. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat M ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [Name](../../aspose.gis.formats.geojson/geojsonoptions/name/) { get; set; } | Nama pada tingkat koleksi fitur (untuk pembuatan lapisan) |
| [NestedPropertiesSeparator](../../aspose.gis.formats.geojson/geojsonoptions/nestedpropertiesseparator/) { get; set; } | Mendapatkan atau mengatur string yang digunakan untuk memisahkan komponen atribut bersarang. Nilai default adalah "_". |
| [ReadBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/readboundingboxes/) { get; set; } | Menentukan apakah Bounding Boxes ('bbox') harus dibaca sebagai atribut dengan nama 'bbox_0', 'bbox_1', dll. Nilai default adalah `false`. String [`NestedPropertiesSeparator`](./nestedpropertiesseparator/) digunakan dalam nama bbox_0, bbox_1,.. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Menentukan apakah menghapus titik yang berada pada segmen yang sama dalam setiap geometri. Nilai default `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Menentukan jarak untuk [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Nilai default `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Menentukan apakah geometri harus divalidasi ketika ditambahkan ke lapisan. Jika disetel ke `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) dipanggil untuk setiap geometri saat ditambahkan ke lapisan, dan jika validasi gagal ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) adalah `false`), [`GisException`](../../aspose.gis/gisexception/) dilempar. |
| [WriteBoundingBoxes](../../aspose.gis.formats.geojson/geojsonoptions/writeboundingboxes/) { get; set; } | Menentukan apakah objek GeoJSON harus menyertakan informasi tentang rentang koordinat untuk Geometri-nya. Jika diatur ke `true`, anggota \"bbox\" dihasilkan untuk setiap geometri (tidak null) ketika ditambahkan ke lapisan. Nilai default adalah `false`. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Menentukan apakah transformasi poligon atau multipoligon menjadi linestring diizinkan. Nilai default `false`. |
| [WriteUnsetAttribute](../../aspose.gis.formats.geojson/geojsonoptions/writeunsetattribute/) { get; set; } | Apakah menulis atribut yang belum diatur dengan menambahkan nilai 'null' |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat X dan Y ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat Z ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Lihat Juga

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.GeoJson](../../aspose.gis.formats.geojson/)
* assembly [Aspose.GIS](../../)



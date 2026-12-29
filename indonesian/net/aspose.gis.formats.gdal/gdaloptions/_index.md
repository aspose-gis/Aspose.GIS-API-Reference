---
title: "Kelas GdalOptions"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Formats.GDAL.GdalOptions. Opsi khusus driver untuk format GDAL"
type: docs
weight: 1880
url: /id/net/aspose.gis.formats.gdal/gdaloptions/
---
## GdalOptions class

Opsi khusus driver untuk format GDAL.

```csharp
public class GdalOptions : DriverOptions
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [GdalOptions](gdaloptions/)(string) | Buat sebuah instance baru. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Menentukan apakah menutup LinearRing yang tidak tertutup dalam setiap geometri. Nilai default `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Menentukan apakah menambahkan titik baru di tengah setiap segmen geometri. Nilai default `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Menentukan apakah menghapus titik-titik dekat dalam setiap geometri. Nilai default `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Menentukan jarak untuk [`DeleteNearPoints`](../../aspose.gis/driveroptions/deletenearpoints/). Nilai default `0`. |
| [FileName](../../aspose.gis.formats.gdal/gdaloptions/filename/) { get; set; } | Nama aplikasi yang akan dijalankan |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Toleransi yang digunakan untuk melinierkan geometri kurva. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat M ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [PathToTempFile](../../aspose.gis.formats.gdal/gdaloptions/pathtotempfile/) { get; } | Jalur ke file sementara. |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Menentukan apakah menghapus titik yang berada pada segmen yang sama dalam setiap geometri. Nilai default `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Menentukan jarak untuk [`SimplifySegments`](../../aspose.gis/driveroptions/simplifysegments/). Nilai default `0`. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Menentukan apakah geometri harus divalidasi ketika ditambahkan ke lapisan. Jika disetel ke `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) dipanggil untuk setiap geometri saat ditambahkan ke lapisan, dan jika validasi gagal ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) adalah `false`), [`GisException`](../../aspose.gis/gisexception/) dilempar. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Menentukan apakah transformasi poligon atau multipoligon menjadi linestring diizinkan. Nilai default `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat X dan Y ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../../aspose.gis/precisionmodel/) yang akan diterapkan pada koordinat Z ketika geometri ditambahkan ke [`VectorLayer`](../../aspose.gis/vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Nilai default adalah [`Exact`](../../aspose.gis/precisionmodel/exact/). |

### Lihat Juga

* class [DriverOptions](../../aspose.gis/driveroptions/)
* namespace [Aspose.Gis.Formats.GDAL](../../aspose.gis.formats.gdal/)
* assembly [Aspose.GIS](../../)



---
title: "Kelas DatabaseDriverOptions"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.DatabaseDriverOptions. Opsi untuk DatabaseDriver"
type: docs
weight: 1420
url: /id/net/aspose.gis/databasedriveroptions/
---
## DatabaseDriverOptions class

Opsi untuk sebuah [`DatabaseDriver`](../databasedriver/).

```csharp
public abstract class DatabaseDriverOptions : DriverOptions
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [CloseLinearRing](../../aspose.gis/driveroptions/closelinearring/) { get; set; } | Menentukan apakah menutup LinearRing yang tidak tertutup dalam setiap geometri. Nilai default `false`. |
| [CreateMidpoints](../../aspose.gis/driveroptions/createmidpoints/) { get; set; } | Menentukan apakah menambahkan titik baru di tengah setiap segmen geometri. Nilai default `false`. |
| [DeleteNearPoints](../../aspose.gis/driveroptions/deletenearpoints/) { get; set; } | Menentukan apakah menghapus titik-titik dekat dalam setiap geometri. Nilai default `false`. |
| [DeleteNearPointsDistance](../../aspose.gis/driveroptions/deletenearpointsdistance/) { get; set; } | Menentukan jarak untuk [`DeleteNearPoints`](../driveroptions/deletenearpoints/). Nilai default `0`. |
| [LinearizationTolerance](../../aspose.gis/driveroptions/linearizationtolerance/) { get; set; } | Toleransi yang digunakan untuk melinierkan geometri kurva. |
| [MPrecisionModel](../../aspose.gis/driveroptions/mprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../precisionmodel/) yang akan diterapkan pada koordinat M ketika geometri ditambahkan ke [`VectorLayer`](../vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../vectorlayer/). Nilai default adalah [`Exact`](../precisionmodel/exact/). |
| [SimplifySegments](../../aspose.gis/driveroptions/simplifysegments/) { get; set; } | Menentukan apakah menghapus titik yang berada pada segmen yang sama dalam setiap geometri. Nilai default `false`. |
| [SimplifySegmentsDistance](../../aspose.gis/driveroptions/simplifysegmentsdistance/) { get; set; } | Menentukan jarak untuk [`SimplifySegments`](../driveroptions/simplifysegments/). Nilai default `0`. |
| [SpatialReferenceSystemMode](../../aspose.gis/databasedriveroptions/spatialreferencesystemmode/) { get; set; } | Menentukan bagaimana SRS geometris yang tidak diketahui untuk basis data harus ditangani ketika ditambahkan ke lapisan. Nilai default adalah ThrowException. |
| [ValidateGeometriesOnWrite](../../aspose.gis/driveroptions/validategeometriesonwrite/) { get; set; } | Menentukan apakah geometri harus divalidasi ketika ditambahkan ke lapisan. Jika disetel ke `true`, [`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) dipanggil untuk setiap geometri saat ditambahkan ke lapisan, dan jika validasi gagal ([`IsValid`](../../aspose.gis.geometries/geometry/isvalid/) bernilai `false`), [`GisException`](../gisexception/) dilempar. |
| [WritePolygonsAsLines](../../aspose.gis/driveroptions/writepolygonsaslines/) { get; set; } | Menentukan apakah transformasi poligon atau multipoligon menjadi linestring diizinkan. Nilai default `false`. |
| [XYPrecisionModel](../../aspose.gis/driveroptions/xyprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../precisionmodel/) yang akan diterapkan pada koordinat X dan Y ketika geometri ditambahkan ke [`VectorLayer`](../vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../vectorlayer/). Nilai default adalah [`Exact`](../precisionmodel/exact/). |
| [ZPrecisionModel](../../aspose.gis/driveroptions/zprecisionmodel/) { get; set; } | Sebuah [`PrecisionModel`](../precisionmodel/) yang akan diterapkan pada koordinat Z ketika geometri ditambahkan ke [`VectorLayer`](../vectorlayer/) atau ketika dibaca dari [`VectorLayer`](../vectorlayer/). Nilai default adalah [`Exact`](../precisionmodel/exact/). |

### Lihat Juga

* class [DriverOptions](../driveroptions/)
* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



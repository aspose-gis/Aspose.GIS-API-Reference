---
title: "Kelas RasterLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Kelas Aspose.Gis.Raster.RasterLayer. Mewakili sebuah lapisan raster"
type: docs
weight: 3830
url: /id/net/aspose.gis.raster/rasterlayer/
---
## RasterLayer class

Mewakili lapisan raster.

```csharp
public abstract class RasterLayer : IDisposable
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| abstract [BandCount](../../aspose.gis.raster/rasterlayer/bandcount/) { get; } | Mendapatkan jumlah pita dalam lapisan raster. |
| [Bounds](../../aspose.gis.raster/rasterlayer/bounds/) { get; } | Mendapatkan batas raster. |
| abstract [CellSize](../../aspose.gis.raster/rasterlayer/cellsize/) { get; } | Mendapatkan ukuran sel atau piksel raster. |
| abstract [Driver](../../aspose.gis.raster/rasterlayer/driver/) { get; } | Mendapatkan [`Driver`](./driver/) yang menginstansiasi lapisan ini. |
| abstract [Height](../../aspose.gis.raster/rasterlayer/height/) { get; } | Mendapatkan tinggi raster dalam piksel. Juga dikenal sebagai jumlah baris. |
| abstract [NoDataValues](../../aspose.gis.raster/rasterlayer/nodatavalues/) { get; } | Mendapatkan nilai yang mewakili latar belakang atau 'tidak ada data' raster. |
| abstract [SpatialReferenceSystem](../../aspose.gis.raster/rasterlayer/spatialreferencesystem/) { get; } | Mendapatkan sistem referensi spasial raster. Bisa `null` jika tidak diketahui. |
| abstract [UpperLeftX](../../aspose.gis.raster/rasterlayer/upperleftx/) { get; } | Mendapatkan koordinat x sudut kiri atas raster. |
| abstract [UpperLeftY](../../aspose.gis.raster/rasterlayer/upperlefty/) { get; } | Mendapatkan koordinat y sudut kiri atas raster. |
| abstract [Width](../../aspose.gis.raster/rasterlayer/width/) { get; } | Mendapatkan lebar raster dalam piksel. Juga dikenal sebagai jumlah kolom. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop_1)(double[]) | Memotong lapisan raster menggunakan masker pita). |
| [Crop](../../aspose.gis.raster/rasterlayer/crop/#crop)(IGeometry, double[]) | Memotong lapisan raster menggunakan bentuk (dan masker pita). |
| [Dispose](../../aspose.gis.raster/rasterlayer/dispose/)() | Melepaskan sumber daya yang digunakan oleh `RasterLayer`. |
| abstract [GetBand](../../aspose.gis.raster/rasterlayer/getband/)(int) | Mendapatkan pita berdasarkan indeks yang ditentukan. |
| virtual [GetExtent](../../aspose.gis.raster/rasterlayer/getextent/)() | Menghitung jangkauan spasial lapisan ini. |
| [GetSpatialPoint](../../aspose.gis.raster/rasterlayer/getspatialpoint/)(int, int) | Mengonversi kolom dan baris yang ditentukan ke koordinat spasial. |
| [GetStatistics](../../aspose.gis.raster/rasterlayer/getstatistics/)(int, bool) | Menghitung statistik ringkasan yang terdiri dari jumlah, total, rata-rata, minimum, maksimum. |
| [GetValues](../../aspose.gis.raster/rasterlayer/getvalues/)(int, int) | Membaca nilai dalam sel yang ditentukan. |
| [GetValuesDump](../../aspose.gis.raster/rasterlayer/getvaluesdump/)(RasterRect) | Membaca nilai dalam blok yang ditentukan sebagai array satu dimensi. |
| [GetValuesOnExpression](../../aspose.gis.raster/rasterlayer/getvaluesonexpression/)(RasterRect, RasterReadExpression) | Membaca dan memproses nilai pita dalam sebuah ekspresi. |
| override [ToString](../../aspose.gis.raster/rasterlayer/tostring/)() | Mengembalikan string yang merepresentasikan objek saat ini. |
| [Warp](../../aspose.gis.raster/rasterlayer/warp/)(WarpOptions) | Membengkokkan lapisan raster ke lapisan lain. |

### Lihat Juga

* namespace [Aspose.Gis.Raster](../../aspose.gis.raster/)
* assembly [Aspose.GIS](../../)



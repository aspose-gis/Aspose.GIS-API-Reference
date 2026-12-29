---
title: "Kelas FileGdbCoordinatePrecisionGrid"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "kelas Aspose.Gis.Formats.FileGdb.FileGdbCoordinatePrecisionGrid. Sebuah grid presisi koordinat di dalam lapisan FileGDB."
type: docs
weight: 1840
url: /id/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/
---
## FileGdbCoordinatePrecisionGrid class

Grid presisi koordinat di dalam lapisan FileGDB.

```csharp
public sealed class FileGdbCoordinatePrecisionGrid
```

## Konstruktor

| Nama | Deskripsi |
| --- | --- |
| [FileGdbCoordinatePrecisionGrid](filegdbcoordinateprecisiongrid/)() | Konstruktor default. |

## Properti

| Nama | Deskripsi |
| --- | --- |
| [MOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/morigin/) { get; set; } | Mendapatkan atau mengatur asal koordinat M. Jika disetel ke `null` nilai default akan digunakan. |
| [MScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/mscale/) { get; set; } | Mendapatkan atau mengatur skala koordinat M. Jika disetel ke `null` nilai default akan digunakan. |
| [XOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xorigin/) { get; set; } | Mendapatkan atau mengatur asal koordinat X. Jika disetel ke `null` nilai default akan digunakan. |
| [XYScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/) { get; set; } | Mendapatkan atau mengatur skala koordinat X dan Y. Jika disetel ke `null` nilai default akan digunakan. |
| [YOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/yorigin/) { get; set; } | Mendapatkan atau mengatur asal koordinat Y. Jika disetel ke `null` nilai default akan digunakan. |
| [ZOrigin](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zorigin/) { get; set; } | Mendapatkan atau mengatur asal koordinat Z. Jika disetel ke `null` nilai default akan digunakan. |
| [ZScale](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/zscale/) { get; set; } | Mendapatkan atau mengatur skala koordinat Z. Jika disetel ke `null` nilai default akan digunakan. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| static [CreateFromRectangle](../../aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/)(IPoint, IPoint) | Membuat `FileGdbCoordinatePrecisionGrid` baru sehingga semua nilai dalam sebuah persegi panjang dapat direpresentasikan. |

## Catatan

Grid presisi koordinat mendefinisikan domain dan resolusi yang valid dari koordinat dalam lapisan FileGDB. Asal mendefinisikan Path ke grid presisi koordinat dalam ruang. Skala mendefinisikan resolusi (semakin besar skala, semakin tepat nilai yang ditulis). Grid presisi menentukan rentang nilai yang valid untuk koordinat:

```csharp
XMin = XOrigin
YMin = YOrigin
ZMin = ZOrigin
MMin = MOrigin
XMax = XOrigin + 9e+15 / XYScale
YMax = YOrigin + 9e+15 / XYScale
ZMax = ZOrigin + 9e+15 / ZScale
MMax = MOrigin + 9e+15 / MScale
```

Setiap koordinat dalam [`VectorLayer`](../../aspose.gis/vectorlayer/) harus berada dalam rentang ini. Koordinat yang berada di luar rentang dapat menyebabkan kesalahan pembacaan nanti dan akan diproses secara salah oleh ArcGIS. Jika Anda tidak menentukan properti apa pun (biarkan `null`) nilai default akan digunakan. Nilai default bergantung pada [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) dari [`VectorLayer`](../../aspose.gis/vectorlayer/). Untuk [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) geografis, defaultnya adalah:

```csharp
XOrigin = -400
YOrigin = -400
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1e9
ZScale  = 1 / ZTolerance * 10
MScale  = 1 / MTolerance * 10
```

Untuk [`SpatialReferenceSystem`](../../aspose.gis.spatialreferencing/spatialreferencesystem/) proyeksi, defaultnya adalah:

```csharp
XOrigin = -2147483647
YOrigin = -2147483647
ZOrigin = -1e5
MOrigin = -1e5
XYScale = 1 / XYTolerance * 10
ZScale  = 1 / ZTolerance  * 10
MScale  = 1 / MTolerance  * 10
```

di mana `XYTolerance`, `ZTolerance`, dan `MTolerance` adalah nilai dari [`FileGdbOptions`](../filegdboptions/).

### Lihat Juga

* namespace [Aspose.Gis.Formats.FileGdb](../../aspose.gis.formats.filegdb/)
* assembly [Aspose.GIS](../../)



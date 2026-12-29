---
title: "FileGdbCoordinatePrecisionGrid.XYScale"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "FileGdbCoordinatePrecisionGrid properti. Mendapatkan atau mengatur skala koordinat X dan Y. Jika disetel ke null nilai default akan digunakan"
type: docs
weight: 60
url: /id/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/xyscale/
---
## FileGdbCoordinatePrecisionGrid.XYScale property

Mendapatkan atau mengatur skala koordinat X dan Y. Jika disetel ke `null` nilai default akan digunakan.

```csharp
public double? XYScale { get; set; }
```

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Argumen tidak positif. |

## Catatan

Nilai default adalah `1e9` untuk [`VectorLayer`](../../../aspose.gis/vectorlayer/) dengan geografis [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dan `XYScale = 1 / XYTolerance * 10` untuk [`VectorLayer`](../../../aspose.gis/vectorlayer/) dengan terproyeksi [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/).

### Lihat Juga

* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)



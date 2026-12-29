---
title: "FileGdbOptions.XYTolerance"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti FileGdbOptions. Toleransi snapping X dan Y"
type: docs
weight: 100
url: /id/net/aspose.gis.formats.filegdb/filegdboptions/xytolerance/
---
## FileGdbOptions.XYTolerance property

Toleransi snapping X dan Y.

```csharp
public double? XYTolerance { get; set; }
```

## Catatan

Ini adalah opsi pembuatan dan tidak memengaruhi pembacaan serta penyuntingan. Parameter ini mengontrol toleransi snapping yang digunakan untuk fitur ArcGIS lanjutan. Ini tidak memengaruhi perilaku Aspose.GIS, tetapi dapat digunakan oleh ArcGIS. Satuan parameter adalah satuan sistem referensi spasial. Jika disetel ke `null`, nilai default akan digunakan. Nilai default tergantung pada sistem referensi spasial dan sama dengan 0.000000008983153 derajat untuk sistem geografis atau 0.001 meter untuk sistem proyeksi (nilai diubah ke satuan sistem referensi spasial). Jika sistem referensi spasial tidak diketahui, defaultnya adalah 0.001.

### Lihat Juga

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



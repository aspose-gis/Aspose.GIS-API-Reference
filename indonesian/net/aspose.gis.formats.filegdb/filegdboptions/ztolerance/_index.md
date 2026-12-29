---
title: "FileGdbOptions.ZTolerance"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti FileGdbOptions. Toleransi snapping Z"
type: docs
weight: 110
url: /id/net/aspose.gis.formats.filegdb/filegdboptions/ztolerance/
---
## FileGdbOptions.ZTolerance property

Toleransi snapping Z.

```csharp
public double? ZTolerance { get; set; }
```

## Catatan

Ini adalah opsi pembuatan dan tidak memengaruhi pembacaan serta penyuntingan. Parameter ini mengontrol toleransi snapping yang digunakan untuk fitur ArcGIS lanjutan. Tidak memengaruhi perilaku Aspose.GIS, tetapi dapat digunakan oleh ArcGIS. Satuan parameter adalah satuan sistem referensi spasial. Jika diatur ke `null`, nilai default akan digunakan. Jika sistem referensi spasial tidak diketahui atau memiliki kurang dari tiga dimensi, nilai default adalah 0.001. Jika sistem referensi spasial memiliki tiga dimensi, nilai default adalah 0.001 meter yang dikonversi ke satuan dimensi ketiga.

### Lihat Juga

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



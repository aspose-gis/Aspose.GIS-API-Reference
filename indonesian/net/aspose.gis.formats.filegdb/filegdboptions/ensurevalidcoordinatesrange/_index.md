---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti FileGdbOptions. Apakah koordinat harus berada dalam rentang yang valid"
type: docs
weight: 30
url: /id/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

Apakah koordinat harus berada dalam rentang yang valid.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## Catatan

Ini adalah opsi pembuatan dan tidak memengaruhi pembacaan serta penyuntingan. Jika diatur ke `true` pengecualian akan dilempar saat mencoba menulis koordinat dengan nilai di luar rentang yang valid. Jika diatur ke `false` koordinat tersebut akan ditulis secara diam-diam. Rentang valid didefinisikan oleh [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/). Lihat dokumentasi [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) untuk mempelajari bagaimana rentang valid ditentukan dari grid presisi koordinat. Defaultnya adalah `false`.

### Lihat Juga

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



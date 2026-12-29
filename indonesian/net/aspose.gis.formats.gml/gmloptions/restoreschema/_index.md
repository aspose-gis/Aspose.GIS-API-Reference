---
title: "GmlOptions.RestoreSchema"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti GmlOptions. Menentukan apakah Aspose.GIS diizinkan untuk mengurai atribut dalam file Gml yang skema XML-nya hilang atau tidak dapat dimuat. Jika disetel ke true, pembaca Aspose.GIS tidak memerlukan keberadaan Skema XML. Defaultnya false."
type: docs
weight: 40
url: /id/net/aspose.gis.formats.gml/gmloptions/restoreschema/
---
## GmlOptions.RestoreSchema property

Menentukan apakah Aspose.GIS diizinkan untuk mengurai atribut dalam file Gml yang skema XML-nya hilang atau tidak dapat dimuat. Jika disetel ke `true`, pembaca Aspose.GIS tidak memerlukan keberadaan Skema XML. Defaultnya adalah `false`.

```csharp
public bool RestoreSchema { get; set; }
```

## Catatan

Driver berusaha secara otomatis mengurai kelas fitur dan properti terkait dengan memindai file serta mencari objek “dikenal” untuk menentukan organisasi. Meskipun pendekatan ini rentan kesalahan, ia memiliki keuntungan dapat bekerja pada file GML bahkan jika skema XML terkait telah hilang atau tidak dapat dimuat dari Internet.

### Lihat Juga

* class [GmlOptions](../)
* namespace [Aspose.Gis.Formats.Gml](../../gmloptions/)
* assembly [Aspose.GIS](../../../)



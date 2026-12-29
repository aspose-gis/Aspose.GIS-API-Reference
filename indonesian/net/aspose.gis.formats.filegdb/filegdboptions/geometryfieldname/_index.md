---
title: "FileGdbOptions.GeometryFieldName"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti FileGdbOptions. Nama bidang geometri"
type: docs
weight: 50
url: /id/net/aspose.gis.formats.filegdb/filegdboptions/geometryfieldname/
---
## FileGdbOptions.GeometryFieldName property

Nama bidang geometri.

```csharp
public string GeometryFieldName { get; set; }
```

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Nilai bukan nama bidang yang valid. Nama bidang yang valid harus: Tidak `null` dan tidak kosong, Dimulai dengan huruf Latin atau garis bawah, Hanya berisi huruf Latin, angka, atau garis bawah |

## Catatan

Ini adalah opsi pembuatan dan tidak memengaruhi pembacaan serta penyuntingan. Menentukan nama bidang geometri (kolom). Nilai default adalah "SHAPE". Jika ada atribut di [`Attributes`](../../../aspose.gis/vectorlayer/attributes/) yang memiliki nama sama dengan nilai properti ini, maka atribut tersebut akan diubah namanya.

### Lihat Juga

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



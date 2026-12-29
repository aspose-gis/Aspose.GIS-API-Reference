---
title: "VectorLayer.Item"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti VectorLayer. Mendapatkan Feature pada indeks yang ditentukan"
type: docs
weight: 70
url: /id/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

Mendapatkan [`Feature`](../../feature/) pada indeks yang ditentukan.

```csharp
public virtual Feature this[int index] { get; }
```

| Parameter | Deskripsi |
| --- | --- |
| indeks | Indeks dari fitur. |

### Property Value

[`Feature`](../../feature/) tersebut.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | dilemparkan jika lapisan dibuka hanya-tulis. |
| ArgumentOutOfRangeException | Indeks berada di luar jangkauan. |
| [GisException](../../gisexception/) | Kesalahan membaca fitur dari file. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



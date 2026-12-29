---
title: "VectorLayer.FindIndex"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode VectorLayer. Mencari indeks Feature sesuai kondisi"
type: docs
weight: 140
url: /id/net/aspose.gis/vectorlayer/findindex/
---
## VectorLayer.FindIndex method

Mencari indeks [`Feature`](../../feature/) sesuai kondisi.

```csharp
public virtual int FindIndex(Func<Feature, bool> match)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| cocok | Func`2 | Predikat untuk pencarian. |

### Nilai Kembali

Indeks berbasis nol dari kemunculan pertama sebuah [`Feature`](../../feature/) yang memenuhi kondisi yang didefinisikan oleh *match*, jika ditemukan; jika tidak, -1.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Jika predikat bernilai null. |

### Lihat Juga

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



---
title: "FeaturesSequence.WhereLinq"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode FeaturesSequence. Menggabungkan kriteria seleksi menjadi satu kueri menggunakan linq"
type: docs
weight: 110
url: /id/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

Menggabungkan kriteria seleksi menjadi satu kueri menggunakan linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| filteringPredicate | Func`2 | Fungsi lambda untuk penyaringan. |

### Nilai Kembali

Fitur dengan nilai atribut yang memenuhi kondisi seleksi.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| NullReferenceException | Jika urutan dasar adalah null atau predikat adalah null. |

### Lihat Juga

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)



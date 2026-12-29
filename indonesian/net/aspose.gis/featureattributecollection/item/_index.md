---
title: "FeatureAttributeCollection.Item"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti FeatureAttributeCollection. Mendapatkan atau mengatur FeatureAttribute pada indeks yang ditentukan"
type: docs
weight: 30
url: /id/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

Mendapatkan atau mengatur [`FeatureAttribute`](../../featureattribute/) pada indeks yang ditentukan.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| Parameter | Deskripsi |
| --- | --- |
| indeks | Indeks berbasis nol dari atribut untuk mendapatkan atau mengatur. |

### Nilai Kembali

Atribut pada indeks yang ditentukan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Indeks berada di luar jangkauan. |
| InvalidOperationException | Mencoba memodifikasi koleksi yang terkunci. |

### Lihat Juga

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

Mendapatkan atau mengatur [`FeatureAttribute`](../../featureattribute/) dengan nama yang ditentukan.

```csharp
public FeatureAttribute this[string name] { get; }
```

| Parameter | Deskripsi |
| --- | --- |
| nama | Nama atribut. |

### Nilai Kembali

Atribut dengan nama yang ditentukan, atau `null` jika tidak ditemukan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Nama atribut adalah `null`. |

### Lihat Juga

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)



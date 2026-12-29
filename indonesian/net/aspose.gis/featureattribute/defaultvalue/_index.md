---
title: "FeatureAttribute.DefaultValue"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "FeatureAttribute properti. Mendapatkan atau mengatur nilai untuk atribut yang menunjukkan data yang hilang"
type: docs
weight: 50
url: /id/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

Mendapatkan atau mengatur nilai untuk atribut, yang menunjukkan data yang hilang.

```csharp
public object DefaultValue { get; set; }
```

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Atribut terkunci. |
| InvalidOperationException | Atribut ini tidak mengizinkan nilai `null`. |

## Catatan

Ini adalah nilai yang mewakili potongan informasi yang hilang, ketika sebuah atribut tidak mengizinkan nilai `null`. Untuk atribut yang mengizinkan nilai `null` ([`CanBeNull`](../canbenull/) == `true`), `DefaultValue` adalah `null` kecuali diubah secara eksplisit.

### Lihat Juga

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)



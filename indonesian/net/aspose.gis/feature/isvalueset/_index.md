---
title: "Feature.IsValueSet"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Feature. Memeriksa apakah nilai atribut telah diatur dalam fitur ini"
type: docs
weight: 90
url: /id/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

Memeriksa apakah nilai atribut telah diatur dalam fitur ini.

```csharp
public bool IsValueSet(string attributeName)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| attributeName | String | Nama atribut. |

### Nilai Kembali

`true` jika nilai untuk atribut yang ditentukan telah diatur; selainnya, `false`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Atribut tidak terkunci. |
| ArgumentException | Atribut dengan nama ini tidak ada di lapisan ini. |
| ArgumentNullException | Nama atribut adalah `null`. |

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



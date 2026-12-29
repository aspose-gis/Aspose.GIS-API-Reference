---
title: "Feature.CopyValues"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Feature. Menyalin nilai atribut dari fitur lain"
type: docs
weight: 20
url: /id/net/aspose.gis/feature/copyvalues/
---
## Feature.CopyValues method

Menyalin nilai atribut dari fitur lain.

```csharp
public void CopyValues(Feature inputFeature)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| inputFeature | Feature | Fitur yang akan disalin nilainya. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen tersebut bernilai `null`. |
| ArgumentException | Atribut dengan nama ini tidak ada di lapisan ini. |
| InvalidOperationException | Atribut tidak terkunci. |
| InvalidOperationException | Nilai input null dan atribut dalam fitur ini tidak boleh null. |
| [GisException](../../gisexception/) | Sebuah atribut memiliki nama yang sama tetapi tipe data berbeda di fitur-fitur. |

## Catatan

Metode ini hanya menyalin atribut dengan nama yang cocok.

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



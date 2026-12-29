---
title: "Feature.SetValue"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Feature. Menetapkan nilai baru untuk sebuah atribut."
type: docs
weight: 100
url: /id/net/aspose.gis/feature/setvalue/
---
## Feature.SetValue&lt;T&gt; method

Mengatur nilai baru untuk sebuah atribut.

```csharp
public void SetValue<T>(string attributeName, T value)
```

| Parameter | Deskripsi |
| --- | --- |
| T | Tipe nilai. |
| attributeName | Nama atribut. |
| nilai | Nilai atribut. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Nama atribut adalah `null`. |
| ArgumentException | Atribut dengan nama ini tidak ada di lapisan ini. |
| InvalidOperationException | Atribut tidak terkunci. |
| InvalidCastException | Tipe nilai tidak mengimplementasikan IConvertible. |
| FormatException | Konversi gagal karena nilai dalam format yang tidak tepat. |
| OverflowException | Konversi gagal karena overflow. |

## Catatan

Metode ini mengonversi nilai secara otomatis ke tipe atribut.

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



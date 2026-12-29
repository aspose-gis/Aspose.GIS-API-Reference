---
title: "Feature.SetValues"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Feature. Mengatur nilai baru untuk semua atribut. Pertimbangkan juga untuk menggunakan metode CopyValues untuk menyederhanakan pengaturan nilai dalam satu panggilan"
type: docs
weight: 120
url: /id/net/aspose.gis/feature/setvalues/
---
## Feature.SetValues method

Mengatur nilai baru untuk semua atribut. Pertimbangkan juga untuk menggunakan metode [`CopyValues`](../copyvalues/) untuk menyederhanakan pengaturan nilai dalam satu panggilan.

```csharp
public int SetValues(object[] values)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | Object[] | Array nilai baru. |

### Nilai Kembali

Jumlah nilai atribut yang diatur.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen tidak boleh `null`. |
| ArgumentException | Atribut dengan nama ini tidak ada di lapisan ini. |
| InvalidOperationException | Atribut tidak terkunci. |
| InvalidCastException | Tipe nilai tidak mengimplementasikan IConvertible. |
| FormatException | Konversi gagal karena nilai dalam format yang tidak tepat. |
| OverflowException | Konversi gagal karena overflow. |

## Catatan

Metode ini mengonversi setiap nilai secara otomatis ke tipe atribut. Panjang array nilai tidak perlu cocok dengan jumlah atribut dalam fitur. Jika panjang array lebih besar dari jumlah atribut, semua nilai dalam array disalin ke atribut; jika lebih kecil, hanya sejumlah nilai sesuai panjang array yang disalin ke atribut, dimulai dari nilai atribut dengan urutan 0.

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



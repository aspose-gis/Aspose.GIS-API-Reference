---
title: "Feature.GetValuesList"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Feature. Mengambil nilai-nilai urutan atribut sebagai daftar."
type: docs
weight: 70
url: /id/net/aspose.gis/feature/getvalueslist/
---
## Feature.GetValuesList&lt;T&gt; method

Mendapatkan nilai urutan atribut sebagai daftar.

```csharp
public List<T> GetValuesList<T>(string attributeName, string separator, int count = 0)
```

| Parameter | Deskripsi |
| --- | --- |
| T | Tipe yang diinginkan untuk nilai-nilai. |
| attributeName | Nama atribut. |
| separator | String yang digunakan untuk memisahkan nama atribut dan nilai indeks urutan. |
| count | Jumlah nilai yang akan dikembalikan (nilai yang hilang diisi dengan null). |

### Nilai Kembali

Daftar nilai atribut yang namanya berbeda berdasarkan nilai indeks urutan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Nama atribut adalah `null`. |
| ArgumentException | Atribut dengan nama ini tidak ada di lapisan ini. |
| InvalidOperationException | Atribut tidak terkunci. |
| InvalidOperationException | Nilai atribut ini belum diatur untuk fitur ini. |
| InvalidCastException | Tipe yang diminta tidak mengimplementasikan IConvertible. |
| InvalidCastException | Nilai atribut adalah `null`, tetapi tipe yang diminta adalah tipe nilai. |
| FormatException | Konversi gagal karena nilai dalam format yang tidak tepat. |
| OverflowException | Konversi gagal karena overflow. |

## Catatan

Ini menggunakan [`GetValue`](../getvalue/) untuk mendapatkan nilai tunggal. Jadi, metode ini mengonversi nilai secara otomatis ke tipe yang diminta dalam parameter tipe generik. Jika atribut dengan indeks 0 tidak ditemukan, akan menghasilkan ArgumentException.

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



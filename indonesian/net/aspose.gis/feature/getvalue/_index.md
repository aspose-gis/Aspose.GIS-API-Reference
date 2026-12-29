---
title: "Feature.GetValue"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Feature. Mengambil nilai dari sebuah atribut"
type: docs
weight: 30
url: /id/net/aspose.gis/feature/getvalue/
---
## GetValue(string) {#getvalue}

Mendapatkan nilai sebuah atribut.

```csharp
public object GetValue(string attributeName)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| attributeName | String | Nama atribut. |

### Nilai Kembali

Nilai atribut.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Nama atribut adalah `null`. |
| ArgumentException | Atribut dengan nama ini tidak ada di lapisan ini. |
| InvalidOperationException | Atribut tidak terkunci. |
| InvalidOperationException | Nilai atribut ini belum diatur untuk fitur ini. |

## Catatan

Jika lapisan tidak mengharuskan fiturnya memiliki nilai untuk semua atribut yang didefinisikan untuk lapisan, metode ini dapat gagal dengan InvalidOperationException ketika nilai yang hilang diminta. Saat bekerja dengan lapisan semacam itu, pertimbangkan untuk menggunakan [`GetValueOrDefault`](../getvalueordefault/).

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValue&lt;T&gt;(string) {#getvalue_1}

Mendapatkan nilai sebuah atribut.

```csharp
public T GetValue<T>(string attributeName)
```

| Parameter | Deskripsi |
| --- | --- |
| T | Tipe yang diinginkan untuk nilai. |
| attributeName | Nama atribut. |

### Nilai Kembali

Nilai atribut.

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

Metode ini mengonversi nilai secara otomatis ke tipe yang diminta dalam parameter tipe generik. Jika lapisan tidak mengharuskan fiturnya memiliki nilai untuk semua atribut yang didefinisikan untuk lapisan, metode ini dapat gagal dengan InvalidOperationException ketika nilai yang hilang diminta. Saat bekerja dengan lapisan semacam itu, pertimbangkan untuk menggunakan [`GetValueOrDefault`](../getvalueordefault/).

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



---
title: "Feature.GetValueOrDefault"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Feature. Mendapatkan nilai atribut atau DefaultValue jika nilai belum diatur atau null"
type: docs
weight: 40
url: /id/net/aspose.gis/feature/getvalueordefault/
---
## GetValueOrDefault&lt;T&gt;(string) {#getvalueordefault_1}

Mendapatkan nilai atribut, atau [`DefaultValue`](../../featureattribute/defaultvalue/) jika nilai belum diatur atau `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName)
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

Metode ini mengonversi nilai secara otomatis ke tipe yang diminta dalam parameter tipe generik.

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault(string, object) {#getvalueordefault}

Mendapatkan nilai atribut, atau [`DefaultValue`](../../featureattribute/defaultvalue/) jika nilai belum diatur atau `null`.

```csharp
public object GetValueOrDefault(string attributeName, object defaultValue = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| attributeName | String | Nama atribut. |
| defaultValue | Objek | Nilai yang akan dikembalikan jika nilai atribut tidak ada. Nilai default adalah `null`. |

### Nilai Kembali

Nilai atribut.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Nama atribut adalah `null`. |
| ArgumentException | Atribut dengan nama ini tidak ada di lapisan ini. |
| InvalidOperationException | Atribut tidak terkunci. |
| InvalidOperationException | Nilai atribut ini belum diatur untuk fitur ini. |

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)

---

## GetValueOrDefault&lt;T&gt;(string, object) {#getvalueordefault_2}

Mendapatkan nilai atribut, atau [`DefaultValue`](../../featureattribute/defaultvalue/) jika nilai belum diatur atau `null`.

```csharp
public T GetValueOrDefault<T>(string attributeName, object defaultValue)
```

| Parameter | Deskripsi |
| --- | --- |
| T | Tipe yang diinginkan untuk nilai. |
| attributeName | Nama atribut. |
| defaultValue | Nilai yang akan dikembalikan jika nilai atribut tidak ada. |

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

Metode ini mengonversi nilai secara otomatis ke tipe yang diminta dalam parameter tipe generik.

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



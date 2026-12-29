---
title: "Kelas Feature"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Aspose.Gis.Feature class. Fitur geografis yang terdiri dari sebuah geometri dan atribut yang ditentukan pengguna"
type: docs
weight: 1620
url: /id/net/aspose.gis/feature/
---
## Feature class

Fitur geografis yang terdiri dari geometri dan atribut yang ditentukan pengguna.

```csharp
public class Feature
```

## Properti

| Nama | Deskripsi |
| --- | --- |
| [Geometry](../../aspose.gis/feature/geometry/) { get; set; } | Mendapatkan atau mengatur geometri dari fitur. Tidak boleh `null`, gunakan [`Null`](../../aspose.gis.geometries/geometry/null/) untuk menunjukkan geometri yang hilang. |

## Metode

| Nama | Deskripsi |
| --- | --- |
| [CopyValues](../../aspose.gis/feature/copyvalues/)(Feature) | Menyalin nilai atribut dari fitur lain. |
| [GetValue](../../aspose.gis/feature/getvalue/#getvalue)(string) | Mendapatkan nilai sebuah atribut. |
| [GetValue&lt;T&gt;](../../aspose.gis/feature/getvalue/#getvalue_1)(string) | Mendapatkan nilai sebuah atribut. |
| [GetValueOrDefault](../../aspose.gis/feature/getvalueordefault/#getvalueordefault)(string, object) | Mendapatkan nilai sebuah atribut, atau [`DefaultValue`](../featureattribute/defaultvalue/) jika nilai belum diatur atau `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_1)(string) | Mendapatkan nilai sebuah atribut, atau [`DefaultValue`](../featureattribute/defaultvalue/) jika nilai belum diatur atau `null`. |
| [GetValueOrDefault&lt;T&gt;](../../aspose.gis/feature/getvalueordefault/#getvalueordefault_2)(string, object) | Mendapatkan nilai sebuah atribut, atau [`DefaultValue`](../featureattribute/defaultvalue/) jika nilai belum diatur atau `null`. |
| [GetValues](../../aspose.gis/feature/getvalues/)(object[], object) | Mengembalikan nilai untuk semua atribut dalam sebuah array. |
| [GetValuesDump](../../aspose.gis/feature/getvaluesdump/)(object) | Mengembalikan nilai untuk semua atribut dalam sebuah array. Pertimbangkan untuk menggunakan metode [`GetValues`](./getvalues/) guna menghindari alokasi memori tambahan. |
| [GetValuesList&lt;T&gt;](../../aspose.gis/feature/getvalueslist/)(string, string, int) | Mendapatkan nilai urutan atribut sebagai daftar. |
| [IsValueNull](../../aspose.gis/feature/isvaluenull/)(string) | Menentukan apakah atribut yang ditentukan telah secara eksplisit diatur ke nilai `null`. |
| [IsValueSet](../../aspose.gis/feature/isvalueset/)(string) | Memeriksa apakah nilai atribut telah diatur dalam fitur ini. |
| [SetValue&lt;T&gt;](../../aspose.gis/feature/setvalue/)(string, T) | Mengatur nilai baru untuk sebuah atribut. |
| [SetValueNull](../../aspose.gis/feature/setvaluenull/)(string) | Mengatur nilai atribut menjadi `null`. |
| [SetValues](../../aspose.gis/feature/setvalues/)(object[]) | Mengatur nilai baru untuk semua atribut. Juga pertimbangkan untuk menggunakan metode [`CopyValues`](./copyvalues/) guna mempermudah pengaturan nilai dalam satu panggilan. |
| [UnsetValue](../../aspose.gis/feature/unsetvalue/)(string) | Menghapus nilai atribut dari fitur ini. |

### Lihat Juga

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



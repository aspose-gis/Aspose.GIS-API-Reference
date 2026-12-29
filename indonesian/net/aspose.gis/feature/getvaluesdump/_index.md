---
title: "Feature.GetValuesDump"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Feature. Mengembalikan nilai untuk semua atribut dalam sebuah array. Pertimbangkan untuk menggunakan metode GetValues untuk menghindari alokasi memori tambahan"
type: docs
weight: 60
url: /id/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

Mengembalikan nilai untuk semua atribut dalam sebuah array. Pertimbangkan untuk menggunakan metode [`GetValues`](../getvalues/) untuk menghindari alokasi memori tambahan.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| defaultValue | Objek | Nilai yang dikembalikan jika nilai atribut tidak ada (unset). Nilai default adalah `null`. Pertimbangkan untuk menggunakan 'DBNull.Value' untuk membedakan antara 'unset' dan nilai '`null`'. |

### Nilai Kembali

Array baru yang akan menyalin nilai-nilai atribut.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen tersebut bernilai `null`. |
| InvalidOperationException | Atribut tidak terkunci. |

## Catatan

Atribut nilai dari fitur disalin ke dalam array nilai yang diberikan sebagai parameter. Untuk atribut dengan nilai yang belum diatur, parameter 'unsetValue' yang ditentukan akan dikembalikan.

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



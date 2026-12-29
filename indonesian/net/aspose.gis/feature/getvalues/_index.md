---
title: "Feature.GetValues"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Feature. Mengembalikan nilai untuk semua atribut dalam sebuah array"
type: docs
weight: 50
url: /id/net/aspose.gis/feature/getvalues/
---
## Feature.GetValues method

Mengembalikan nilai untuk semua atribut dalam sebuah array.

```csharp
public int GetValues(object[] values, object defaultValue = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nilai | Object[] | Array yang akan diisi dengan nilai-nilai atribut. |
| defaultValue | Objek | Nilai yang dikembalikan jika nilai atribut tidak ada (unset). Nilai default adalah `null`. Pertimbangkan untuk menggunakan 'DBNull.Value' untuk membedakan antara 'unset' dan nilai '`null`'. |

### Nilai Kembali

Sejumlah atribut telah disalin.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen tersebut bernilai `null`. |
| InvalidOperationException | Atribut tidak terkunci. |

## Catatan

Nilai atribut dari fitur disalin ke dalam array nilai yang diberikan sebagai parameter. Untuk atribut dengan nilai unset, parameter 'unsetValue' yang ditentukan dikembalikan. Panjang array nilai tidak harus sama dengan jumlah atribut dalam fitur. Jika panjang array lebih besar daripada jumlah atribut, semua nilai atribut disalin ke dalam array; jika lebih kecil, hanya sejumlah nilai atribut sebanyak panjang array yang disalin ke dalam array, dimulai dari nilai atribut dengan urutan 0.

### Lihat Juga

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



---
title: "PrecisionModel.Rounding"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode PrecisionModel. Mengembalikan model presisi pembulatan. Menurut model presisi pembulatan, hanya sejumlah digit terbatas yang signifikan"
type: docs
weight: 20
url: /id/net/aspose.gis/precisionmodel/rounding/
---
## PrecisionModel.Rounding method

Mengembalikan model presisi pembulatan. Menurut model presisi pembulatan, hanya sejumlah terbatas digit yang signifikan.

```csharp
public static PrecisionModel Rounding(int significantDigits)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| significantDigits | Int32 | Jumlah digit signifikan. |

### Nilai Kembali

Model Presisi Pembulatan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Jumlah digit signifikan kurang dari 0 atau lebih dari 15. |

## Catatan

Saat diterapkan pada koordinat, kode berikut digunakan untuk mengurangi presisi:

```csharp
double rounded = Math.Round(value, significantDigits);
```

### Lihat Juga

* class [PrecisionModel](../)
* namespace [Aspose.Gis](../../precisionmodel/)
* assembly [Aspose.GIS](../../../)



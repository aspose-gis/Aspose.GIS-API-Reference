---
title: "NumericFormat.General"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode NumericFormat. Mengonversi angka ke notasi yang lebih ringkas, baik titik tetap maupun ilmiah, tergantung pada tipe angka dan apakah ada spesifikator presisi. Disarankan untuk digunakan"
type: docs
weight: 30
url: /id/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

Mengonversi angka ke notasi yang lebih ringkas, baik titik tetap maupun ilmiah, tergantung pada tipe angka dan apakah ada spesifikasi presisi. Disarankan untuk digunakan.

```csharp
public static NumericFormat General(int precision = 0)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| precision | Int32 | Presisi menentukan jumlah maksimum digit signifikan yang dapat muncul dalam string hasil. Jika presisi nol, nilai "15" digunakan. Presisi maksimum yang tersedia adalah "17". |

### Nilai Kembali

Spesifikator Format General.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Jumlah digit signifikan kurang dari 0 atau lebih dari 17. |

## Catatan

Secara internal kode menghasilkan string angka untuk WKT melalui: coordinate.ToString("G", CultureInfo.InvariantCulture).

### Lihat Juga

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)



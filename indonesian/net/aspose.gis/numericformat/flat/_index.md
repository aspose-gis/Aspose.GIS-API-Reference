---
title: "NumericFormat.Flat"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode NumericFormat. Mengonversi angka menjadi teks titik tetap tanpa notasi ilmiah"
type: docs
weight: 20
url: /id/net/aspose.gis/numericformat/flat/
---
## NumericFormat.Flat method

Mengonversi angka menjadi teks titik tetap tanpa notasi ilmiah.

```csharp
public static NumericFormat Flat(int significantDigits)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| significantDigits | Int32 | Jumlah digit signifikan. Presisi maksimum yang tersedia adalah "308" |

### Nilai Kembali

Spesifikator Presisi Pembulatan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Jumlah digit signifikan kurang dari 0 atau lebih dari 308. |

## Catatan

Secara internal kode menghasilkan string angka untuk WKT melalui: coordinate.ToString("0.##..", CultureInfo.InvariantCulture) keputusan.

### Lihat Juga

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)



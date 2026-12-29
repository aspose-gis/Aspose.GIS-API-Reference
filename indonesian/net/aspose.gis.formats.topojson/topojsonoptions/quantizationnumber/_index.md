---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti TopoJsonOptions. Menentukan nomor kuantisasi yang digunakan untuk mengkuantisasi koordinat dan melakukan delta‑encode pada busur dalam TopoJSON output"
type: docs
weight: 50
url: /id/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

Menentukan angka kuantisasi yang digunakan untuk mengkuantisasi koordinat dan melakukan delta-encoding pada busur dalam TopoJSON keluaran.

```csharp
public int? QuantizationNumber { get; set; }
```

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | Argumen kurang dari dua. |

## Catatan

Ini adalah opsi penulisan - tidak memengaruhi pembacaan. Opsi ini bersifat saling eksklusif dengan [`Transform`](../transform/) - hanya satu dari dua opsi ini yang dapat tidak `null`. Jika opsi ini tidak `null` - koordinat TopoJSON output akan dikuantisasi dan busur akan delta‑encoded dengan nomor kuantisasi yang ditentukan. Nomor kuantisasi menentukan jumlah maksimum nilai yang dapat diekspresikan per dimensi dalam koordinat yang dikuantisasi; biasanya dipilih pangkat sepuluh. Nilai default adalah `null`.

### Lihat Juga

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)



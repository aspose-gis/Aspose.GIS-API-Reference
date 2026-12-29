---
title: "Dataset.OpenLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Dataset. Membuka lapisan dengan nama yang ditentukan untuk dibaca"
type: docs
weight: 130
url: /id/net/aspose.gis/dataset/openlayer/
---
## Dataset.OpenLayer method

Membuka lapisan dengan nama yang ditentukan untuk membaca.

```csharp
public abstract VectorLayer OpenLayer(string name, DriverOptions options = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | String | Nama lapisan yang akan dibuka. |
| opsi | DriverOptions | Opsi buka. |

### Nilai Kembali

Lapisan yang dibuka untuk dibaca.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Lapisan dengan nama yang ditentukan tidak ada; objek Options memiliki tipe yang tidak tepat untuk dataset ini. |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk dataset ini. |
| ArgumentNullException | Namanya adalah `null`. |
| [GisException](../../gisexception/) | Kesalahan membaca fitur dari lapisan. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)



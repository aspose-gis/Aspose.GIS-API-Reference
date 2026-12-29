---
title: "Dataset.OpenLayerAt"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Dataset. Membuka lapisan pada indeks yang ditentukan untuk dibaca"
type: docs
weight: 140
url: /id/net/aspose.gis/dataset/openlayerat/
---
## Dataset.OpenLayerAt method

Membuka lapisan pada indeks yang ditentukan untuk membaca.

```csharp
public abstract VectorLayer OpenLayerAt(int index, DriverOptions options = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| indeks | Int32 | Indeks lapisan yang akan dibuka. |
| opsi | DriverOptions | Opsi buka. |

### Nilai Kembali

Lapisan yang dibuka untuk dibaca.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk dataset ini. |
| ArgumentOutOfRangeException | Indeks berada di luar jangkauan |
| ArgumentException | Objek Options memiliki tipe yang tidak tepat untuk dataset ini. |
| [GisException](../../gisexception/) | Kesalahan membaca fitur dari lapisan. |
| IOException | Terjadi kesalahan I/O. |

### Lihat Juga

* class [VectorLayer](../../vectorlayer/)
* class [DriverOptions](../../driveroptions/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)



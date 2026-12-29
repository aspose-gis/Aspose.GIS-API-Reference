---
title: "Dataset.EditLayer"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Dataset. Membuka lapisan dengan nama yang ditentukan untuk diedit"
type: docs
weight: 90
url: /id/net/aspose.gis/dataset/editlayer/
---
## Dataset.EditLayer method

Membuka lapisan dengan nama yang ditentukan untuk penyuntingan.

```csharp
public abstract VectorLayer EditLayer(string name, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | String | Nama lapisan yang akan diedit. |
| opsi | DriverOptions | Opsi buka. |
| spatialReferenceSystem | SpatialReferenceSystem | Sistem referensi spasial untuk geometri baru. |

### Nilai Kembali

Lapisan terbuka untuk diedit.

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
* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Dataset](../)
* namespace [Aspose.Gis](../../dataset/)
* assembly [Aspose.GIS](../../../)



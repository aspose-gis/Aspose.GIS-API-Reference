---
title: "Dataset.EditLayerAt"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Dataset. Membuka lapisan dengan nama yang ditentukan untuk diedit"
type: docs
weight: 100
url: /id/net/aspose.gis/dataset/editlayerat/
---
## Dataset.EditLayerAt method

Membuka lapisan dengan nama yang ditentukan untuk penyuntingan.

```csharp
public abstract VectorLayer EditLayerAt(int index, DriverOptions options = null, 
    SpatialReferenceSystem spatialReferenceSystem = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| indeks | Int32 | Indeks lapisan yang akan diedit. |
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



---
title: "SpatialReferenceSystem.CreateProjected"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode SpatialReferenceSystem. Buat SRS terproyeksi dari parameter khusus"
type: docs
weight: 380
url: /id/net/aspose.gis.spatialreferencing/spatialreferencesystem/createprojected/
---
## SpatialReferenceSystem.CreateProjected method

Buat SRS terproyeksi dari parameter khusus.

```csharp
public static ProjectedSpatialReferenceSystem CreateProjected(
    ProjectedSpatialReferenceSystemParameters parameters, Identifier identifier = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| parameter | ProjectedSpatialReferenceSystemParameters | Parameter untuk dibuat dari. |
| pengidentifikasi | Pengidentifikasi | Identifier, yang akan dilampirkan ke SRS. Melampirkan Identifier tidak akan mengubah parameter SRS lainnya. Terserah Anda untuk memastikan konsistensi identifier dan parameter SRS. |

### Nilai Kembali

SRS Terproyeksi Baru.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | SRS dasar dalam parameter adalah `null`. Metode proyeksi dalam parameter adalah `null`. |

### Lihat Juga

* class [ProjectedSpatialReferenceSystem](../../projectedspatialreferencesystem/)
* class [ProjectedSpatialReferenceSystemParameters](../../projectedspatialreferencesystemparameters/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



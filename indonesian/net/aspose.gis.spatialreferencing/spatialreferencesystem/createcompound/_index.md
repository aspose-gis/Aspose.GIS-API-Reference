---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode SpatialReferenceSystem. Buat SRS gabungan"
type: docs
weight: 340
url: /id/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

Buat SRS komposit.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | String | Nama SRS baru. |
| head | SpatialReferenceSystem | Head SRS dari SRS baru. |
| tail | SpatialReferenceSystem | Tail SRS dari SRS baru. |
| pengidentifikasi | Pengidentifikasi | Identifier, yang akan dilampirkan ke SRS. Melampirkan Identifier tidak akan mengubah parameter SRS lainnya. Terserah Anda untuk memastikan konsistensi identifier dan parameter SRS. |

### Nilai Kembali

SRS Gabungan Baru.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Setiap argumen kecuali *identifier* adalah `null`. |
| InvalidOperationException | *head* atau *tail* adalah SRS majemuk itu sendiri. |

### Lihat Juga

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



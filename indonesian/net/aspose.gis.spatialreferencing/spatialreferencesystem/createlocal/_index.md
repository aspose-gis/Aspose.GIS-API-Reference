---
title: "SpatialReferenceSystem.CreateLocal"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode SpatialReferenceSystem. Buat Sistem Referensi Spasial lokal"
type: docs
weight: 370
url: /id/net/aspose.gis.spatialreferencing/spatialreferencesystem/createlocal/
---
## SpatialReferenceSystem.CreateLocal method

Buat Sistem Referensi Spasial lokal.

```csharp
public static LocalSpatialReferenceSystem CreateLocal(string name, LocalDatum datum, Unit unit, 
    ICollection<Axis> axises, Identifier identifier = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | String | Nama Sistem Referensi Spasial. |
| datum | LocalDatum | Datum yang akan digunakan dalam SRS. |
| unit | Unit | Unit yang akan digunakan dalam SRS. |
| axises | ICollection`1 | Axises yang akan digunakan dalam SRS. Harus tidak kosong |
| pengidentifikasi | Pengidentifikasi | Identifier, yang akan dilampirkan ke SRS. Melampirkan Identifier tidak akan mengubah parameter SRS lainnya. Terserah Anda untuk memastikan konsistensi identifier dan parameter SRS. |

### Nilai Kembali

Sistem Referensi Spasial Lokal Baru.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Harus ada setidaknya satu sumbu. |
| InvalidOperationException | *axises* kosong. |
| ArgumentNullException | Setiap argumen, kecuali *identifier*, bernilai null. |

### Lihat Juga

* class [LocalSpatialReferenceSystem](../../localspatialreferencesystem/)
* class [LocalDatum](../../localdatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



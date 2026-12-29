---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "SpatialReferenceSystem metode. Membuat SRS vertikal"
type: docs
weight: 390
url: /id/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

Buat SRS vertikal.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | String | Nama SRS. Jika `null`. |
| verticalDatum | VerticalDatum | Datum yang akan digunakan dalam SRS. |
| verticalUnit | Unit | Unit yang akan digunakan dalam SRS. Jika `null`, [`Meter`](../../unit/meter/) akan digunakan. |
| verticalAxis | Sumbu | Sumbu dengan arah \"up\" atau \"down\", yang akan digunakan dalam SRS. Jika `null`, sumbu dengan arah up akan digunakan. |
| pengidentifikasi | Pengidentifikasi | Identifier, yang akan dilampirkan ke SRS. Melampirkan Identifier tidak akan mengubah parameter SRS lainnya. Terserah Anda untuk memastikan konsistensi identifier dan parameter SRS. |

### Nilai Kembali

SRS Vertikal Baru.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | *verticalAxis* direction tidak up atau down. |
| ArgumentNullException | Beberapa parameter yang diperlukan bernilai null. |

### Lihat Juga

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



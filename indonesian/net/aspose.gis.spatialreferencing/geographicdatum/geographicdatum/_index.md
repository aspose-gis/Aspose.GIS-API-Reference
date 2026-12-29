---
title: "GeographicDatum.GeographicDatum"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Konstruktor GeographicDatum. Membuat instance baru"
type: docs
weight: 10
url: /id/net/aspose.gis.spatialreferencing/geographicdatum/geographicdatum/
---
## GeographicDatum constructor

Membuat instance baru.

```csharp
public GeographicDatum(string name, Ellipsoid ellipsoid, 
    BursaWolfParameters toWgs84Parameters = null, Identifier identifier = null)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| nama | String | Nama datum ini. |
| ellipsoid | Ellipsoid | Elipsoid dari datum ini. Tidak boleh null. |
| toWgs84Parameters | BursaWolfParameters | Parameter, yang dapat diberikan ke formula bursa wolf, untuk mengonversi koordinat dalam datum ini menjadi koordinat dalam datum WGS84. Jika datum ini mendekati WGS84 dan tidak diperlukan transformasi, berikan parameter bursa wolf dengan semua nilai diatur ke 0. Jika null, ToWgs84 akan diatur ke parameter [`IsNull`](../../bursawolfparameters/isnull/). |
| pengidentifikasi | Pengidentifikasi | Pengidentifikasi datum ini. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | elipsoid adalah null. |

### Lihat Juga

* class [Ellipsoid](../../ellipsoid/)
* class [BursaWolfParameters](../../bursawolfparameters/)
* class [Identifier](../../identifier/)
* class [GeographicDatum](../)
* namespace [Aspose.Gis.SpatialReferencing](../../geographicdatum/)
* assembly [Aspose.GIS](../../../)



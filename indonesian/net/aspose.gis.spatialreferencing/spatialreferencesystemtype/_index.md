---
title: "Enum SpatialReferenceSystemType"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Aspose.Gis.SpatialReferencing.SpatialReferenceSystemType enum. Mewakili tipe sistem referensi spasial"
type: docs
weight: 4720
url: /id/net/aspose.gis.spatialreferencing/spatialreferencesystemtype/
---
## SpatialReferenceSystemType enumeration

Mewakili jenis sistem referensi spasial.

```csharp
public enum SpatialReferenceSystemType
```

### Nilai

| Nama | Nilai | Deskripsi |
| --- | --- | --- |
| Unknown | `0` | Nilai default. Dapat dikembalikan dari [`Type`](../spatialreferencesystem/type/) jika ini adalah SRS komposit dengan kombinasi SRS dasar yang tidak valid. Lihat [`IsCompound`](../spatialreferencesystem/iscompound/). |
| Geographic | `1` | Geographic SRS didasarkan pada longitude angular dan latitude angular. Geographic SRS dapat dikonversi ke [`GeographicSpatialReferenceSystem`](../geographicspatialreferencesystem/) melalui metode [`AsGeographic`](../spatialreferencesystem/asgeographic/). |
| Geocentric | `2` | Geocentric SRS adalah SRS kartesian tiga dimensi dengan asal di pusat Bumi. Geocentric SRS dapat dikonversi ke [`GeocentricSpatialReferenceSystem`](../geocentricspatialreferencesystem/) melalui metode [`AsGeocentric`](../spatialreferencesystem/asgeocentric/). |
| Projected | `3` | Projected SRS didasarkan pada X linear dan Y linear. Ini merupakan hasil penerapan proyeksi pada Geographic SRS. Projected SRS dapat dikonversi ke [`ProjectedSpatialReferenceSystem`](../projectedspatialreferencesystem/) melalui metode [`AsProjected`](../spatialreferencesystem/asprojected/). |
| Vertical | `4` | Vertical SRS menggambarkan koordinat tinggi linear. Vertical SRS dapat dikonversi ke [`VerticalSpatialReferenceSystem`](../verticalspatialreferencesystem/) melalui metode [`AsVertical`](../spatialreferencesystem/asvertical/). |
| Local | `5` | Local SRS mengaitkan koordinat dengan suatu objek, bukan Bumi. Local SRS dapat dikonversi ke [`LocalSpatialReferenceSystem`](../localspatialreferencesystem/) melalui metode [`AsLocal`](../spatialreferencesystem/aslocal/). |

### Lihat Juga

* namespace [Aspose.Gis.SpatialReferencing](../../aspose.gis.spatialreferencing/)
* assembly [Aspose.GIS](../../)



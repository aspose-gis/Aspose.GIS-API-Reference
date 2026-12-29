---
title: "IGeometry.GetDistanceTo"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menghitung jarak minimum antara geometri ini dan geometri yang ditentukan"
type: docs
weight: 230
url: /id/net/aspose.gis.geometries/igeometry/getdistanceto/
---
## IGeometry.GetDistanceTo method

Menghitung jarak minimum antara geometri ini dan geometri yang ditentukan.

```csharp
public double GetDistanceTo(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry untuk mencari jaraknya. |

### Nilai Kembali

Jika kedua geometry tidak [`IsEmpty`](../isempty/) - jarak antara titik terdekat dari geometry tersebut. Jika setidaknya satu geometry kosong, -1 akan dikembalikan.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



---
title: "Geometry.GetDistanceTo"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menghitung jarak minimum antara geometry ini dan geometry yang ditentukan."
type: docs
weight: 240
url: /id/net/aspose.gis.geometries/geometry/getdistanceto/
---
## Geometry.GetDistanceTo method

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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometry tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometry ke sistem referensi spasial yang sama. |

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



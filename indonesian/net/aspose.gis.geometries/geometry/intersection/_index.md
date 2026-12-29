---
title: "Geometry.Intersection"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Membuat irisan antara geometri ini dan geometri yang ditentukan"
type: docs
weight: 270
url: /id/net/aspose.gis.geometries/geometry/intersection/
---
## Geometry.Intersection method

Membangun irisan antara geometri ini dan geometri yang ditentukan.

```csharp
public IGeometry Intersection(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometri untuk menghitung irisan dengan. |

### Nilai Kembali

Sebuah geometri yang mewakili irisan antara geometri ini dan sebuah argumen. Geometri hasil berisi himpunan titik yang ada di kedua geometri ini dan argumen.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | *other* adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometry tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometry ke sistem referensi spasial yang sama. |

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



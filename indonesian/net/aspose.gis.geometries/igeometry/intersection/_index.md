---
title: "IGeometry.Intersection"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Membuat irisan antara geometri ini dan geometri yang ditentukan"
type: docs
weight: 260
url: /id/net/aspose.gis.geometries/igeometry/intersection/
---
## IGeometry.Intersection method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



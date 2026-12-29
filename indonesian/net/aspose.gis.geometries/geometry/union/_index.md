---
title: "Geometry.Union"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menggabungkan geometri ini dengan geometri yang ditentukan"
type: docs
weight: 440
url: /id/net/aspose.gis.geometries/geometry/union/
---
## Geometry.Union method

Menggabungkan geometri ini dan geometri yang ditentukan.

```csharp
public IGeometry Union(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometri untuk digabungkan. |

### Nilai Kembali

Sebuah geometri yang mewakili gabungan antara geometri ini dan argumen. Geometri hasil berisi himpunan titik yang ada di geometri ini atau di argumen.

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



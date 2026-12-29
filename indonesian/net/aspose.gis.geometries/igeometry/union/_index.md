---
title: "IGeometry.Union"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menggabungkan geometri ini dengan geometri yang ditentukan"
type: docs
weight: 370
url: /id/net/aspose.gis.geometries/igeometry/union/
---
## IGeometry.Union method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



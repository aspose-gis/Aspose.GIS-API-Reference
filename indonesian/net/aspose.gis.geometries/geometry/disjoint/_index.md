---
title: "Geometry.Disjoint"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menentukan apakah geometri ini terpisah (disjoint) dari geometri yang ditentukan."
type: docs
weight: 190
url: /id/net/aspose.gis.geometries/geometry/disjoint/
---
## Geometry.Disjoint method

Menentukan apakah geometri ini tidak berpotongan dengan geometri yang ditentukan.

```csharp
public bool Disjoint(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` jika geometri ini "spatially disjoint" dari geometri lain. `false` sebaliknya.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometry tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometry ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah geometri-geometri terpisah dalam hal matriks irisan DE-9IM. Pada dasarnya, metode ini menguji bahwa dua geometri tidak memiliki titik yang sama. Metode ini setara dengan:

```csharp
this.Relate(other, "FF*FF****");
```

Lihat OpenGIS Simple Features Specification untuk detail lebih lanjut tentang DE-9IM.

### Lihat Juga

* method [Intersects](../../igeometry/intersects/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



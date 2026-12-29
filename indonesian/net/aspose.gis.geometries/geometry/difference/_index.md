---
title: "Geometry.Difference"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Mengurangi geometry yang ditentukan dari geometry ini"
type: docs
weight: 180
url: /id/net/aspose.gis.geometries/geometry/difference/
---
## Geometry.Difference method

Mengurangkan geometri yang ditentukan dari geometri ini.

```csharp
public IGeometry Difference(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry untuk dikurangkan. |

### Nilai Kembali

Sebuah geometry yang mewakili selisih antara geometry ini dan sebuah argumen. Geometry hasil berisi kumpulan titik yang ada di geometry ini tetapi tidak ada di argumen.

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



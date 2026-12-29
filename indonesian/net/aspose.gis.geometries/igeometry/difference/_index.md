---
title: "IGeometry.Difference"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Mengurangi geometri yang ditentukan dari geometri ini"
type: docs
weight: 170
url: /id/net/aspose.gis.geometries/igeometry/difference/
---
## IGeometry.Difference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



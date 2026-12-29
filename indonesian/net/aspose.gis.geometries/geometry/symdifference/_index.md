---
title: "Geometry.SymDifference"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Membuat selisih simetris antara geometri ini dan geometri yang ditentukan"
type: docs
weight: 380
url: /id/net/aspose.gis.geometries/geometry/symdifference/
---
## Geometry.SymDifference method

Membangun selisih simetris antara geometri ini dan geometri yang ditentukan.

```csharp
public IGeometry SymDifference(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometri untuk menghitung selisih simetris dengan. |

### Nilai Kembali

Sebuah geometri yang mewakili selisih simetris antara geometri ini dan argumen. Geometri hasil berisi himpunan titik yang ada di salah satu geometri tetapi tidak ada di keduanya.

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



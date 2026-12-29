---
title: "IGeometry.SymDifference"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Membuat selisih simetris antara geometri ini dan geometri yang ditentukan"
type: docs
weight: 330
url: /id/net/aspose.gis.geometries/igeometry/symdifference/
---
## IGeometry.SymDifference method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



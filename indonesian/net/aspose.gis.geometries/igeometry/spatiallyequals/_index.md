---
title: "IGeometry.SpatiallyEquals"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menentukan apakah geometri ini secara spasial sama dengan geometri yang ditentukan"
type: docs
weight: 320
url: /id/net/aspose.gis.geometries/igeometry/spatiallyequals/
---
## IGeometry.SpatiallyEquals method

Menentukan apakah geometri ini secara spasial sama dengan geometri yang ditentukan.

```csharp
public bool SpatiallyEquals(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` if this geometry "spatially equals" to specified geometry. `false` otherwise.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji kesetaraan dalam hal matriks irisan DE-9IM. Metode ini tidak bergantung pada urutan komponen (misalnya urutan cincin interior dalam poligon), nilai Z dan M. Pada dasarnya, metode ini menguji bahwa dua geometri menempati "ruang" yang sama ketika diproyeksikan ke ruang dua dimensi. Metode ini setara dengan:

```csharp
this.Relate(other, "T*F**FFF*");
```

Lihat OpenGIS Simple Features Specification untuk detail lebih lanjut tentang DE-9IM.

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



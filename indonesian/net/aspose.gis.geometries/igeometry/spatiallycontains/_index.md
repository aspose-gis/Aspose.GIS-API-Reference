---
title: "IGeometry.SpatiallyContains"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menentukan apakah geometri ini secara spasial mengandung geometri yang ditentukan"
type: docs
weight: 310
url: /id/net/aspose.gis.geometries/igeometry/spatiallycontains/
---
## IGeometry.SpatiallyContains method

Menentukan apakah geometri ini secara spasial berisi geometri yang ditentukan.

```csharp
public bool SpatiallyContains(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` jika geometri ini "spatially contains" geometri lain. `false` sebaliknya.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah satu geometri berisi geometri lain dalam hal matriks irisan DE-9IM. Metode ini setara dengan:

```csharp
other.Within(this);
```

### Lihat Juga

* method [Within](../within/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



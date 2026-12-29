---
title: "IGeometry.CoveredBy"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menentukan apakah geometri ini ditutupi oleh geometri yang ditentukan"
type: docs
weight: 140
url: /id/net/aspose.gis.geometries/igeometry/coveredby/
---
## IGeometry.CoveredBy method

Menentukan apakah geometri ini ditutupi oleh geometri yang ditentukan.

```csharp
public bool CoveredBy(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` jika geometri ini \"spatially covered by\" geometri lain. `false` sebaliknya.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah satu geometri ditutupi oleh geometri lain dalam hal matriks perpotongan DE-9IM. Metode ini setara dengan:

```csharp
other.Covers(this);
```

### Lihat Juga

* method [SpatiallyContains](../spatiallycontains/)
* method [Covers](../covers/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



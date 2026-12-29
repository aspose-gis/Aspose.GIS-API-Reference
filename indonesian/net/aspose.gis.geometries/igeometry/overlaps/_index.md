---
title: "IGeometry.Overlaps"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menentukan apakah geometri ini tumpang tindih dengan geometri yang ditentukan"
type: docs
weight: 280
url: /id/net/aspose.gis.geometries/igeometry/overlaps/
---
## IGeometry.Overlaps method

Menentukan apakah geometri ini tumpang tindih dengan geometri yang ditentukan.

```csharp
public bool Overlaps(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` jika geometry ini "spatially overlaps" geometry lain. `false` jika tidak.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah geometry tumpang tindih menurut matriks irisan DE-9IM. Dua geometry tumpang tindih jika mereka memiliki beberapa, tetapi tidak semua, titik interior yang sama dan irisan geometry memiliki dimensi yang sama dengan geometry itu sendiri. Untuk dua geometry Point atau dua geometry Surface, metode ini setara dengan:

```csharp
this.Relate(other, "T*T***T**");
```

Untuk dua geometry Line, metode ini setara dengan:

```csharp
this.Relate(other, "1*T***T**");
```

Untuk dua geometri dengan [`Dimension`](../dimension/) yang tidak sama, metode ini selalu mengembalikan `false`. Lihat OpenGIS Simple Features Specification untuk detail lebih lanjut tentang DE-9IM dan hubungan \"spatially overlaps\".

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



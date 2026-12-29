---
title: "Geometry.Covers"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menentukan apakah geometri ini menutupi geometri yang ditentukan"
type: docs
weight: 160
url: /id/net/aspose.gis.geometries/geometry/covers/
---
## Geometry.Covers method

Menentukan apakah geometri ini menutupi geometri yang ditentukan.

```csharp
public bool Covers(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` jika geometri ini "spatially covers" geometri lain. `false` sebaliknya.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometry tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometry ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah satu geometri menutupi geometri lain dalam hal matriks irisan DE-9IM. Satu geometri menutupi geometri lain jika geometri tersebut berisi setiap titik dari geometri lain. Metode ini mirip dengan [`SpatiallyContains`](../../igeometry/spatiallycontains/), tetapi mengembalikan `true` lebih sering, karena tidak membedakan antara titik interior dan batas. Jadi, jika geometri A berada pada batas geometri B, [`SpatiallyContains`](../../igeometry/spatiallycontains/) mengembalikan `false`, sementara metode ini mengembalikan `true`. Metode ini setara dengan:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Lihat Juga

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



---
title: "IGeometry.Covers"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menentukan apakah geometri ini meliputi geometri yang ditentukan"
type: docs
weight: 150
url: /id/net/aspose.gis.geometries/igeometry/covers/
---
## IGeometry.Covers method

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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah satu geometri meliputi geometri lain dalam hal matriks interseksi DE-9IM. Satu geometri meliputi geometri lain, jika geometri tersebut berisi setiap titik dari geometri lain. Metode ini mirip dengan [`SpatiallyContains`](../spatiallycontains/), tetapi mengembalikan `true` lebih sering, karena tidak membedakan antara titik interior dan batas. Jadi, jika geometri A berada pada batas geometri B, [`SpatiallyContains`](../spatiallycontains/) mengembalikan `false`, sementara metode ini mengembalikan `true`. Metode ini setara dengan:

```csharp
this.Relate(other, "T*****FF*") || this.Relate(other, "*T****FF*") || this.Relate(other, "***T**FF*) || this.Relate(other, "***T*FF*");
```

### Lihat Juga

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



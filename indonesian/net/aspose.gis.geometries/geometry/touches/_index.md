---
title: "Geometry.Touches"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menentukan apakah geometri ini dan geometri yang ditentukan bersentuhan"
type: docs
weight: 430
url: /id/net/aspose.gis.geometries/geometry/touches/
---
## Geometry.Touches method

Menentukan apakah geometri ini dan geometri yang ditentukan bersentuhan.

```csharp
public bool Touches(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` jika geometri ini "spatially touches" geometri lain. `false` sebaliknya.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometry tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometry ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah geometri saling menyentuh satu sama lain dalam hal matriks irisan DE-9IM. Dua geometri saling menyentuh jika mereka memiliki setidaknya satu titik batas yang sama, tetapi tidak ada titik interior. Artinya: dua [`LineString`](../../linestring/) menyentuh satu sama lain jika mereka berbagi titik akhir, tetapi tidak berbagi segmen, dua poligon menyentuh satu sama lain jika mereka berbagi bagian dari cincin luar atau dalam, tetapi interior mereka tidak tumpang tindih. Metode ini setara dengan:

```csharp
this.Relate(other, "FT*******") || this.Relate(other, "F**T*****") || this.Relate(other, "F***T****");
```

Lihat Spesifikasi Fitur Sederhana OpenGIS untuk detail lebih lanjut tentang DE-9IM dan hubungan "spatially touches".

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



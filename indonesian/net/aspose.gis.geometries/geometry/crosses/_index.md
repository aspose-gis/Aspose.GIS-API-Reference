---
title: "Geometry.Crosses"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menentukan apakah geometri ini dan geometri yang ditentukan melintasi"
type: docs
weight: 170
url: /id/net/aspose.gis.geometries/geometry/crosses/
---
## Geometry.Crosses method

Menentukan apakah geometri ini dan geometri yang ditentukan saling bersilangan.

```csharp
public bool Crosses(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` jika geometri ini "spasial melintasi" geometri lain. `false` sebaliknya.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometry tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometry ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah geometri melintasi satu sama lain berdasarkan matriks interseksi DE-9IM. Dua geometri melintasi satu sama lain jika mereka memiliki beberapa, tetapi tidak semua, titik interior yang sama dan dimensi interseksi lebih kecil daripada dimensi setidaknya satu dari geometri tersebut. Misalnya: dua [`LineString`](../../linestring/) melintasi jika membentuk huruf 'X', sebuah LineString dan sebuah [`Polygon`](../../polygon/) melintasi jika LineString melewati interior sebuah Polygon. Lihat OpenGIS Simple Features Specification untuk detail lebih lanjut tentang DE-9IM dan hubungan "spasial melintasi".

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



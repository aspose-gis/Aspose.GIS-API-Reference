---
title: "Geometry.Relate"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menentukan apakah matriks interseksi DE9IM dari geometry ini dan geometry yang ditentukan cocok dengan pola yang diberikan."
type: docs
weight: 300
url: /id/net/aspose.gis.geometries/geometry/relate/
---
## Geometry.Relate method

Menentukan apakah matriks irisan DE-9IM dari geometri ini dan geometri yang ditentukan cocok dengan pola yang diberikan.

```csharp
public bool Relate(IGeometry other, string intersectionPatternMatrix)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |
| intersectionPatternMatrix | String | Polanya untuk dicocokkan. Ini harus berupa string dengan panjang 9. Setiap karakter dalam string mewakili dimensi yang diharapkan dari sebuah interseksi: karakter 0 - antara interior geometry. karakter 1 - antara interior geometry ini dan batas geometry lain. karakter 2 - antara interior geometry ini dan eksterior geometry lain. karakter 3 - antara batas geometry ini dan interior geometry lain. karakter 4 - antara batas-batas geometry. karakter 5 - antara batas geometry ini dan eksterior geometry lain. karakter 6 - antara eksterior geometry ini dan interior geometry lain. karakter 7 - antara eksterior geometry ini dan batas geometry lain. karakter 8 - antara eksterior geometry. Nilai yang mungkin untuk setiap karakter adalah: * - nilai apa saja;F - tidak ada interseksi;T - ada interseksi;0 - interseksi titik (mis. titik bersama);1 - interseksi garis (mis. segmen garis bersama);2 - interseksi area (mis. bagian poligon yang berbagi); Sebagai contoh, pola interseksi "F0*******" berarti, bahwa tidak boleh ada interseksi antara interior geometry dan interseksi antara batas geometry harus berupa titik. Lihat Spesifikasi Fitur Sederhana OpenGIS untuk detail lebih lanjut tentang pola matriks interseksi. |

### Nilai Kembali

`true` jika matriks interseksi ini cocok dengan pola; `false` sebaliknya.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | *other* adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometry tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometry ke sistem referensi spasial yang sama. |

## Catatan

Metode ini membangun matriks interseksi DE-9IM dan mencocokkannya dengan pola. Lihat OpenGIS Simple Features Specification untuk detail lebih lanjut tentang matriks interseksi DE-9IM.

## Contoh

Kode berikut:

```csharp
geometry.Relate(other, "T*F**FFF*");
```

akan mendeteksi apakah geometri secara spasial sama.

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



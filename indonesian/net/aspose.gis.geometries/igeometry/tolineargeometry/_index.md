---
title: "IGeometry.ToLinearGeometry"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Mengembalikan versi nonkurva yang perkiraan atau setara dari geometri ini menggunakan toleransi default"
type: docs
weight: 350
url: /id/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default.

```csharp
public IGeometry ToLinearGeometry()
```

### Nilai Kembali

Sebuah geometri yang tidak memiliki geometri kurva. Ini setara dengan `ToLinearGeometry` dengan `tolerance` default. `Tolerance` default didefinisikan oleh [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri ini:  Untuk SRS terproyeksi, Tolerance adalah 0.001 meter (dalam satuan SRS)  Untuk SRS geografis, Tolerance adalah `1e-5` derajat (dalam satuan SRS)  Untuk SRS tidak diketahui, Tolerance adalah `1e-5`  Untuk detail lebih lanjut tentang transformasi yang diterapkan, lihat spesifikasi `ToLinearGeometry`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| toleransi | Double | `tolerance` yang akan digunakan. Hasil dijamin kurang dari `tolerance` dari geometri melengkung, kecuali jumlah titik yang diperlukan untuk melineariskan geometri melebihi maksimum per-kuadran yang saat ini sebesar 10000 titik. |

### Nilai Kembali

Sebuah geometri yang tidak memiliki geometri kurva. Transformasi berikut diterapkan: CircularStrings dilineariskan (diubah menjadi LineStrings dengan *tolerance* yang ditentukan) CompoundCurves digabungkan menjadi `LineString`s CurvePolygons diubah menjadi Polygons MultiCurves diubah menjadi MultiLineStrings MultiSurfaces diubah menjadi MultiPolygons  Akibatnya, [`HasCurveGeometry`](../hascurvegeometry/) dari geometri output adalah `false`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` kurang dari atau sama dengan `0`. |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



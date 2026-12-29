---
title: "IGeometryCollection.ToLinearGeometry"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometryCollection. Mengembalikan versi non-kurva yang mendekati atau setara dari geometry ini menggunakan tolerance default."
type: docs
weight: 60
url: /id/net/aspose.gis.geometries/igeometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Nilai Kembali

Sebuah geometry yang tidak memiliki geometry kurva. Ini adalah setara dengan `ToLinearGeometry` dengan `tolerance` default. Nilai `tolerance` default bergantung pada [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dari geometry ini:  Untuk SRS terproyeksi Tolerance adalah 0.001 meter (dalam satuan SRS)  Untuk SRS geografis Tolerance adalah `1e-5` derajat (dalam satuan SRS)  Untuk SRS tidak diketahui Tolerance adalah `1e-5` Untuk detail lebih lanjut tentang transformasi yang diterapkan, lihat spesifikasi `ToLinearGeometry`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| toleransi | Double | `tolerance` yang akan digunakan. Hasil dijamin kurang dari `tolerance` dari geometri melengkung, kecuali jumlah titik yang diperlukan untuk melinierkan geometri melebihi maksimum per-kuadran, saat ini sebesar 10000 titik. |

### Nilai Kembali

Suatu geometri yang tidak memiliki geometri kurva. Transformasi berikut diterapkan: CircularStrings dilineariskan (diubah menjadi LineString dengan *tolerance* yang ditentukan) CompoundCurves digabungkan menjadi `LineString`s CurvePolygons diubah menjadi Polygons MultiCurves diubah menjadi MultiCurves MultiSurfaces diubah menjadi MultiPolygons  Sebagai hasilnya, [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) dari geometri output adalah `false`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` kurang dari atau sama dengan `0`. |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IGeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../igeometrycollection/)
* assembly [Aspose.GIS](../../../)



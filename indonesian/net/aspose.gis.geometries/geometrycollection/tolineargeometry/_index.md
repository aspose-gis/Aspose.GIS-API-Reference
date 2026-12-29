---
title: "GeometryCollection.ToLinearGeometry"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode GeometryCollection. Mengambil versi nonkurva yang mendekati atau setara dari geometri ini menggunakan toleransi default"
type: docs
weight: 220
url: /id/net/aspose.gis.geometries/geometrycollection/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default.

```csharp
public IGeometryCollection ToLinearGeometry()
```

### Nilai Kembali

Suatu geometri yang tidak memiliki geometri kurva. Ini adalah setara dengan [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/) dengan `tolerance` default. Nilai `tolerance` default bergantung pada [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dari geometri ini:  Untuk SRS terproyeksi Tolerance adalah 0.001 meter (dalam satuan SRS)  Untuk SRS geografis Tolerance adalah `1e-5` derajat (dalam satuan SRS)  Untuk SRS tidak diketahui Tolerance adalah `1e-5` Untuk detail lebih lanjut tentang transformasi yang diterapkan, lihat spesifikasi [`ToLinearGeometry`](../../igeometrycollection/tolineargeometry/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan.

```csharp
public IGeometryCollection ToLinearGeometry(double tolerance)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| toleransi | Double | `tolerance` yang akan digunakan. Hasil dijamin kurang dari `tolerance` dari geometri melengkung. |

### Nilai Kembali

Suatu geometri yang tidak memiliki geometri kurva. Transformasi berikut diterapkan: CircularStrings dilineariskan (diubah menjadi LineString dengan *tolerance* yang ditentukan) CompoundCurves digabungkan menjadi `LineString`s CurvePolygons diubah menjadi Polygons MultiCurves diubah menjadi MultiCurves MultiSurfaces diubah menjadi MultiPolygons  Sebagai hasilnya, [`HasCurveGeometry`](../../igeometry/hascurvegeometry/) dari geometri output adalah `false`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` kurang dari atau sama dengan `0`. |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IGeometryCollection](../../igeometrycollection/)
* class [GeometryCollection](../)
* namespace [Aspose.Gis.Geometries](../../geometrycollection/)
* assembly [Aspose.GIS](../../../)



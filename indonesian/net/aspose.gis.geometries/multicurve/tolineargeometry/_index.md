---
title: "MultiCurve.ToLinearGeometry"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "MultiCurve metode. Mendapatkan versi nonkurva yang mendekati atau setara dari geometri ini menggunakan toleransi yang ditentukan"
type: docs
weight: 70
url: /id/net/aspose.gis.geometries/multicurve/tolineargeometry/
---
## ToLinearGeometry(double) {#tolineargeometry_5}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| toleransi | Double | `tolerance` yang akan digunakan. Hasil dijamin kurang dari `tolerance` dari geometri melengkung, kecuali jumlah titik yang diperlukan untuk melinierkan geometri melebihi maksimum per-kuadran, saat ini sebesar 10000 titik. |

### Nilai Kembali

A [`IMultiLineString`](../../imultilinestring/) yang mendekati atau setara dengan [`IMultiCurve`](../../imulticurve/): Jika objek ini adalah [`IMultiLineString`](../../imultilinestring/) itu sendiri hasilnya setara dengan objek ini Jika objek ini bukan [`IMultiLineString`](../../imultilinestring/) - semua kurva dilineariskan dan `IMultiLineString` baru dibuat

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` kurang dari atau sama dengan `0`. |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry() {#tolineargeometry_4}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Nilai Kembali

A [`IMultiLineString`](../../imultilinestring/) yang mendekati atau setara dengan [`IMultiCurve`](../../imulticurve/). Ini adalah setara dengan [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) dengan `tolerance` default. Nilai `tolerance` default bergantung pada [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dari geometri ini: Untuk SRS proyeksi Toleransi adalah 0.001 meter (dalam satuan SRS) Untuk SRS geografis Toleransi adalah `1e-5` derajat (dalam satuan SRS) Untuk SRS tidak diketahui Toleransi adalah `1e-5` Untuk detail lebih lanjut tentang transformasi yang diterapkan, lihat spesifikasi [`ToLinearGeometry`](../../imulticurve/tolineargeometry/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)



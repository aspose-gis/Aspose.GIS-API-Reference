---
title: "IMultiCurve.ToLinearGeometry"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IMultiCurve. Mendapatkan versi nonkurva yang mendekati atau setara dari geometry ini menggunakan toleransi default"
type: docs
weight: 20
url: /id/net/aspose.gis.geometries/imulticurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default.

```csharp
public IMultiLineString ToLinearGeometry()
```

### Nilai Kembali

Sebuah [`IMultiLineString`](../../imultilinestring/) yang mendekati atau setara dengan [`IMultiCurve`](../) ini. Ini adalah setara dengan `ToLinearGeometry` dengan `tolerance` default. Nilai `tolerance` default bergantung pada [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dari geometry ini:  Untuk SRS terproyeksi Tolerance adalah 0.001 meter (dalam satuan SRS)  Untuk SRS geografis Tolerance adalah `1e-5` derajat (dalam satuan SRS)  Untuk SRS tidak diketahui Tolerance adalah `1e-5` Untuk detail lebih lanjut tentang transformasi yang diterapkan, lihat spesifikasi `ToLinearGeometry`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| toleransi | Double | `tolerance` yang akan digunakan. Hasil dijamin kurang dari `tolerance` dari geometri melengkung, kecuali jumlah titik yang diperlukan untuk melinierkan geometri melebihi maksimum per-kuadran, saat ini sebesar 10000 titik. |

### Nilai Kembali

Sebuah [`IMultiLineString`](../../imultilinestring/) yang mendekati atau setara dengan [`IMultiCurve`](../): Jika objek ini adalah [`IMultiLineString`](../../imultilinestring/) itu sendiri, hasilnya setara dengan objek ini. Jika objek ini bukan [`IMultiLineString`](../../imultilinestring/) - semua kurva dilinierkan dan `IMultiLineString` baru dibuat

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` kurang dari atau sama dengan `0`. |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IMultiLineString](../../imultilinestring/)
* interface [IMultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../imulticurve/)
* assembly [Aspose.GIS](../../../)



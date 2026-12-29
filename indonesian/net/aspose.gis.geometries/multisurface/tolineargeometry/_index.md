---
title: "MultiSurface.ToLinearGeometry"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode MultiSurface. Mendapatkan versi nonkurva yang mendekati atau setara dari geometri ini menggunakan toleransi default"
type: docs
weight: 60
url: /id/net/aspose.gis.geometries/multisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_4}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### Nilai Kembali

A [`IMultiPolygon`](../../imultipolygon/) yang mendekati atau setara dengan [`IMultiSurface`](../../imultisurface/) ini. Ini adalah setara dengan [`ToLinearGeometry`](../../imultisurface/tolineargeometry/) dengan `tolerance` default. Nilai `tolerance` default bergantung pada [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dari geometri ini:  Untuk SRS proyeksi, toleransi adalah 0.001 meter (dalam satuan SRS)  Untuk SRS geografis, toleransi adalah `1e-5` derajat (dalam satuan SRS)  Untuk SRS tidak diketahui, toleransi adalah `1e-5` Untuk detail lebih lanjut tentang transformasi yang diterapkan, lihat spesifikasi [`ToLinearGeometry`](../../imultisurface/tolineargeometry/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_5}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| toleransi | Double | `tolerance` yang akan digunakan. Hasil dijamin kurang dari `tolerance` dari geometri melengkung, kecuali jumlah titik yang diperlukan untuk melinierkan geometri melebihi maksimum per-kuadran, saat ini sebesar 10000 titik. |

### Nilai Kembali

A [`IMultiPolygon`](../../imultipolygon/) yang mendekati atau setara dengan [`IMultiSurface`](../../imultisurface/) ini:  Jika objek ini adalah [`IMultiPolygon`](../../imultipolygon/) itu sendiri, hasilnya setara dengan objek ini. Jika objek ini bukan [`IMultiPolygon`](../../imultipolygon/) - semua permukaan dilineariskan dan `IMultiPolygon` baru dibuat

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` kurang dari atau sama dengan `0`. |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IMultiPolygon](../../imultipolygon/)
* class [MultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../multisurface/)
* assembly [Aspose.GIS](../../../)



---
title: "Surface.ToLinearGeometry"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Surface. Mendapatkan versi nonkurva yang mendekati atau setara dari geometri ini menggunakan toleransi default"
type: docs
weight: 40
url: /id/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default.

```csharp
public IPolygon ToLinearGeometry()
```

### Nilai Kembali

Sebuah [`IPolygon`](../../ipolygon/) yang mendekati atau setara dengan `ISurface` ini. Ini adalah setara dengan [`ToLinearGeometry`](../../isurface/tolineargeometry/) dengan `tolerance` default. Nilai default `tolerance` bergantung pada [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dari geometri ini:  Untuk SRS terproyeksi Toleransi adalah 0.001 meter (dalam satuan SRS)  Untuk SRS geografis Toleransi adalah `1e-5` derajat (dalam satuan SRS)  Untuk SRS tidak dikenal Toleransi adalah `1e-5` Untuk detail lebih lanjut tentang transformasi yang diterapkan, lihat spesifikasi [`ToLinearGeometry`](../../isurface/tolineargeometry/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan.

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| toleransi | Double | `tolerance` yang akan digunakan. Hasil dijamin kurang dari `tolerance` dari geometri melengkung, kecuali jumlah titik yang diperlukan untuk melinierkan geometri melebihi maksimum per-kuadran, saat ini sebesar 10000 titik. |

### Nilai Kembali

Sebuah [`IPolygon`](../../ipolygon/) yang mendekati atau setara dengan `ISurface` ini:  Jika objek ini sendiri adalah [`IPolygon`](../../ipolygon/), hasilnya setara dengan objek ini. Jika objek ini bukan [`IPolygon`](../../ipolygon/), objek ini dilinierkan dan [`IPolygon`](../../ipolygon/) dibuat.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` kurang dari atau sama dengan `0`. |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)



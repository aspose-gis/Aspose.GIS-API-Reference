---
title: "ICurve.ToLinearGeometry"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode ICurve. Mendapatkan versi nonkurva yang mendekati atau setara dari geometri ini menggunakan toleransi default"
type: docs
weight: 50
url: /id/net/aspose.gis.geometries/icurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` default.

```csharp
public ILineString ToLinearGeometry()
```

### Nilai Kembali

Sebuah [`ILineString`](../../ilinestring/) yang mendekati atau setara dengan kurva ini. Ini adalah setara dari `ToLinearGeometry` dengan `tolerance` default. Nilai `tolerance` default bergantung pada [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) dari geometri ini:  Untuk SRS proyeksi Tolerance adalah 0.001 meter (dalam satuan SRS)  Untuk SRS geografis Tolerance adalah `1e-5` derajat (dalam satuan SRS)  Untuk SRS tidak diketahui Tolerance adalah `1e-5` Untuk detail lebih lanjut tentang transformasi yang diterapkan, lihat spesifikasi `ToLinearGeometry`.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [ILineString](../../ilinestring/)
* interface [ICurve](../)
* namespace [Aspose.Gis.Geometries](../../icurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

Mendapatkan versi perkiraan atau ekuivalen non-kurva dari geometri ini menggunakan `tolerance` yang ditentukan.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| toleransi | Double | `tolerance` yang akan digunakan. Hasil dijamin kurang dari `tolerance` dari geometri melengkung, kecuali jumlah titik yang diperlukan untuk melinierkan geometri melebihi maksimum per-kuadran, saat ini sebesar 10000 titik. |

### Nilai Kembali

Sebuah [`ILineString`](../../ilinestring/) yang mendekati atau setara dengan kurva ini:  Jika objek ini adalah [`ILineString`](../../ilinestring/) itu sendiri, hasilnya setara dengan objek ini. Jika objek ini adalah [`ICircularString`](../../icircularstring/), hasilnya adalah string melingkar yang dilineariskan dengan *tolerance* yang ditentukan. Jika objek ini adalah [`ICompoundCurve`](../../icompoundcurve/) - semua kurva darinya dilineariskan dan kemudian digabungkan menjadi [`ILineString`](../../ilinestring/).

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` kurang dari atau sama dengan `0`. |
| InvalidOperationException | Geometri ini tidak valid dengan cara sehingga operasi tidak dapat diselesaikan. |

### Lihat Juga

* interface [ILineString](../../ilinestring/)
* interface [ICurve](../)
* namespace [Aspose.Gis.Geometries](../../icurve/)
* assembly [Aspose.GIS](../../../)



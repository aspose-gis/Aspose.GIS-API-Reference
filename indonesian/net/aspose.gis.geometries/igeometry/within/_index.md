---
title: "IGeometry.Within"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menentukan apakah geometri ini berada dalam rentang yang ditentukan"
type: docs
weight: 380
url: /id/net/aspose.gis.geometries/igeometry/within/
---
## Within(Extent) {#within}

Menentukan apakah geometri ini berada dalam rentang yang ditentukan.

```csharp
public bool Within(Extent extent)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| extent | Extent | Extent tersebut. |

### Nilai Kembali

`true` jika geometry ini berada dalam rentang; `false` jika tidak.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |

### Lihat Juga

* method [Contains](../../../aspose.gis/extent/contains/)
* class [Extent](../../../aspose.gis/extent/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## Within(IGeometry) {#within_1}

Menentukan apakah geometri ini berada dalam geometri yang ditentukan.

```csharp
public bool Within(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` jika geometry ini "spatially within" geometry lain. `false` jika tidak.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah satu geometry berada dalam geometry lain dalam hal matriks irisan DE-9IM. Satu geometry berada dalam geometry lain, jika geometry lain mencakup setiap titik dari geometry tersebut dan interior geometry beririsan. Metode ini setara dengan:

```csharp
this.Relate(other, "T*F**F***");
```

Lihat OpenGIS Simple Features Specification untuk detail lebih lanjut tentang DE-9IM dan hubungan "spatially within".

### Lihat Juga

* method [SpatiallyContains](../spatiallycontains/)
* method [CoveredBy](../coveredby/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



---
title: "Geometry.Within"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menentukan apakah geometry ini berada dalam rentang yang ditentukan"
type: docs
weight: 450
url: /id/net/aspose.gis.geometries/geometry/within/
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
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometry tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometry ke sistem referensi spasial yang sama. |

## Catatan

Metode ini menguji apakah satu geometry berada dalam geometry lain dalam hal matriks irisan DE-9IM. Satu geometry berada dalam geometry lain, jika geometry lain mencakup setiap titik dari geometry tersebut dan interior geometry beririsan. Metode ini setara dengan:

```csharp
this.Relate(other, "T*F**F***");
```

Lihat OpenGIS Simple Features Specification untuk detail lebih lanjut tentang DE-9IM dan hubungan "spatially within".

### Lihat Juga

* method [SpatiallyContains](../../igeometry/spatiallycontains/)
* method [CoveredBy](../../igeometry/coveredby/)
* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



---
title: "Geometry.Intersects"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Geometry. Menentukan apakah geometry ini beririsan dengan extent yang ditentukan"
type: docs
weight: 280
url: /id/net/aspose.gis.geometries/geometry/intersects/
---
## Intersects(Extent) {#intersects}

Menentukan apakah geometri ini berpotongan dengan rentang yang ditentukan.

```csharp
public bool Intersects(Extent extent)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| extent | Extent | Extent tersebut. |

### Nilai Kembali

`true` jika geometri ini berpotongan dengan extent; `false` sebaliknya.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |

### Lihat Juga

* method [Intersects](../../../aspose.gis/extent/intersects/)
* class [Extent](../../../aspose.gis/extent/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Menentukan apakah geometri ini dan geometri yang ditentukan berpotongan.

```csharp
public bool Intersects(IGeometry other)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| lain | IGeometry | Sebuah geometry. |

### Nilai Kembali

`true` jika geometri ini \"spatially intersects\" geometri lain. `false` sebaliknya.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | Salah satu geometry tidak valid sehingga operasi tidak dapat diselesaikan. |
| ArgumentException | [`SpatialReferenceSystem`](../../igeometry/spatialreferencesystem/) dari geometry tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometry ke sistem referensi spasial yang sama. |

## Catatan

Metode ini setara dengan:

```csharp
!this.Disjoint(other);
```

Ini adalah negasi dari [`Disjoint`](../../igeometry/disjoint/). Lihat [`Disjoint`](../../igeometry/disjoint/) untuk detail lebih lanjut.

### Lihat Juga

* interface [IGeometry](../../igeometry/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



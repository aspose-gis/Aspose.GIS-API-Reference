---
title: "IGeometry.Intersects"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode IGeometry. Menentukan apakah geometri ini berpotongan dengan rentang yang ditentukan"
type: docs
weight: 270
url: /id/net/aspose.gis.geometries/igeometry/intersects/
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
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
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
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari geometri tidak setara. Anda dapat menggunakan [`SpatialReferenceSystemTransformation`](../../../aspose.gis.spatialreferencing/spatialreferencesystemtransformation/) untuk mengonversi geometri ke sistem referensi spasial yang sama. |

## Catatan

Metode ini setara dengan:

```csharp
!this.Disjoint(other);
```

Ini adalah negasi dari [`Disjoint`](../disjoint/). Lihat [`Disjoint`](../disjoint/) untuk detail lebih lanjut.

### Lihat Juga

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



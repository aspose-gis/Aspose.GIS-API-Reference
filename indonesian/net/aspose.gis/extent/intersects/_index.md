---
title: "Extent.Intersects"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode Extent. Menentukan apakah extent ini berpotongan dengan argumen"
type: docs
weight: 190
url: /id/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Menentukan apakah ekstensi ini berpotongan dengan argumen.

```csharp
public bool Intersects(Extent extent)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| extent | Extent | Extent lain. |

### Nilai Kembali

Nilai, yang menunjukkan apakah extent ini berpotongan dengan argumen.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari extent ini dan argumen keduanya tidak `null` dan tidak sama satu sama lain. |

### Lihat Juga

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Menentukan apakah ekstensi ini berpotongan dengan argumen.

```csharp
public bool Intersects(IGeometry geometry)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| geometri | IGeometry | Geometri untuk menguji perpotongan |

### Nilai Kembali

Nilai, yang menunjukkan apakah extent ini berpotongan dengan argumen.

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) dari extent ini dan argumen keduanya tidak `null` dan tidak sama satu sama lain. |

### Lihat Juga

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



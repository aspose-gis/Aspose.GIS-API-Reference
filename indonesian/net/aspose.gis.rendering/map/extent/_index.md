---
title: "Map.Extent"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Properti Map. Menentukan batas peta yang akan dirender. Jika disetel ke null, extent dihitung selama rendering untuk menyertakan semua geometri di semua lapisan"
type: docs
weight: 40
url: /id/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

Menentukan batas peta yang akan dirender. Jika disetel ke `null`, ekstensi dihitung selama rendering untuk menyertakan semua geometri di semua lapisan.

```csharp
public Extent Extent { get; set; }
```

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) adalah `false`.[`Width`](../../../aspose.gis/extent/width/) kurang atau sama dengan nol.[`Height`](../../../aspose.gis/extent/height/) kurang atau sama dengan nol.[`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) adalah `null`. |

## Catatan

Jika sistem referensi spasial dari extent tidak sama dengan sistem referensi spasial dari peta, extent akan diubah ke sistem referensi spasial target selama rendering.

### Lihat Juga

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)



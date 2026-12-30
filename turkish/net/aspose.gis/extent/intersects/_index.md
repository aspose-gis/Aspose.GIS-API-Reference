---
title: "Extent.Intersects"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Extent yöntemi. Bu extent'in argümanla kesişip kesişmediğini belirler"
type: docs
weight: 190
url: /tr/net/aspose.gis/extent/intersects/
---
## Intersects(Extent) {#intersects}

Bu kapsamın argümanla kesişip kesişmediğini belirler.

```csharp
public bool Intersects(Extent extent)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kapsam | Kapsam | Başka bir extent. |

### Dönüş Değeri

Bu extent'in argümanla kesişip kesişmediğini gösteren değer.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) bu extent'in ve argümanın her ikisi de `null` değildir ve birbirine eşit değildir. |

### Ayrıca Bakınız

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Intersects(IGeometry) {#intersects_1}

Bu kapsamın argümanla kesişip kesişmediğini belirler.

```csharp
public bool Intersects(IGeometry geometry)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| geometri | IGeometry | Kesişmeyi test etmek için bir geometri |

### Dönüş Değeri

Bu extent'in argümanla kesişip kesişmediğini gösteren değer.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) bu extent'in ve argümanın her ikisi de `null` değildir ve birbirine eşit değildir. |

### Ayrıca Bakınız

* interface [IGeometry](../../../aspose.gis.geometries/igeometry/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



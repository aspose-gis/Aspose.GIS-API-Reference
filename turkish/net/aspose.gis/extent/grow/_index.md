---
title: "Extent.Grow"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Extent yöntemi. Bu kapsamı, argümanı içerecek şekilde büyütür."
type: docs
weight: 160
url: /tr/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

Bu kapsamı, argümanı içerecek şekilde genişletir.

```csharp
public void Grow(Extent extent)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| kapsam | Kapsam | Diğer kapsam. |

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) bu extent'in ve argümanın her ikisi de `null` değildir ve birbirine eşit değildir. |

## Açıklamalar

Eğer bu SRS'nin [`SpatialReferenceSystem`](../spatialreferencesystem/) `null` ise, argümanın SRS'siyle güncellenir.

### Ayrıca Bakınız

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

Bu kapsamı, belirtilen noktayı içerecek şekilde genişletir.

```csharp
public void Grow(double x, double y)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| x | Double | Dahil edilecek X koordinatı. |
| y | Double | Dahil edilecek Y koordinatı. |

### Ayrıca Bakınız

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



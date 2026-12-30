---
title: "Extent.GetTransformed"
second_title: "Aspose.GIS for .NET API Referansı"
description: "Extent yöntemi. Bu kapsamı içeren, belirtilen SpatialReferenceSystem içinde yeni bir kapsam döndürür."
type: docs
weight: 150
url: /tr/net/aspose.gis/extent/gettransformed/
---
## Extent.GetTransformed method

Bu kapsamı içeren, belirtilen [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) içinde yeni bir kapsam döndürür.

```csharp
public Extent GetTransformed(SpatialReferenceSystem targetSrs)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Dönüştürülecek [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/). |

### Dönüş Değeri

Bu kapsamın belirtilen SRS'ye dönüşümünün sonucu.

### İstisnalar

| istisna | koşul |
| --- | --- |
| ArgumentNullException | Argüman `null`. |
| NotSupportedException | Sağlanan SRS'ye dönüşüm desteklenmiyor. |
| [TransformationException](../../../aspose.gis.spatialreferencing/transformationexception/) | Dönüşüm başarısız oldu. |
| InvalidOperationException | [`SpatialReferenceSystem`](../spatialreferencesystem/) bu kapsamın `null` değeridir. |

### Ayrıca Bakınız

* class [SpatialReferenceSystem](../../../aspose.gis.spatialreferencing/spatialreferencesystem/)
* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



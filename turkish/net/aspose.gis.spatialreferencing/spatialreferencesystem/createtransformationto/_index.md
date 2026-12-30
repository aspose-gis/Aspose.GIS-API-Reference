---
title: "SpatialReferenceSystem.CreateTransformationTo"
second_title: "Aspose.GIS for .NET API Referansı"
description: "SpatialReferenceSystem yöntemi. Bu SpatialReferenceSystem'ten başka bir SpatialReferenceSystem'e dönüşüm oluşturur"
type: docs
weight: 180
url: /tr/net/aspose.gis.spatialreferencing/spatialreferencesystem/createtransformationto/
---
## SpatialReferenceSystem.CreateTransformationTo method

Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm oluşturur.

```csharp
public SpatialReferenceSystemTransformation CreateTransformationTo(SpatialReferenceSystem targetSrs)
```

| Parametre | Tür | Açıklama |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | Başka bir `SpatialReferenceSystem`. |

### Dönüş Değeri

Bu `SpatialReferenceSystem`'den başka bir `SpatialReferenceSystem`'e dönüşüm.

### İstisnalar

| istisna | koşul |
| --- | --- |
| NotSupportedException | `SpatialReferenceSystem` ile argüman arasındaki dönüşüm desteklenmiyor. Bu, projeksiyonlardan birinin desteklenmemesi veya sistemlerden birinin [`VerticalSpatialReferenceSystem`](../../verticalspatialreferencesystem/) ya da [`LocalSpatialReferenceSystem`](../../localspatialreferencesystem/) olması durumunda meydana gelebilir. |
| [TransformationException](../../transformationexception/) | Dönüşüm, `SpatialReferenceSystem` içindeki hatalı parametreler nedeniyle oluşturulamadı. |

### Ayrıca Bakınız

* method [TryCreateTransformationTo](../trycreatetransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



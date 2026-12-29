---
title: "SpatialReferenceSystem.TryCreateTransformationTo"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة SpatialReferenceSystem. ينشئ تحويلًا من هذا SpatialReferenceSystem إلى SpatialReferenceSystem آخر"
type: docs
weight: 230
url: /ar/net/aspose.gis.spatialreferencing/spatialreferencesystem/trycreatetransformationto/
---
## SpatialReferenceSystem.TryCreateTransformationTo method

ينشئ تحويلًا من هذا `SpatialReferenceSystem` إلى `SpatialReferenceSystem` آخر.

```csharp
public bool TryCreateTransformationTo(SpatialReferenceSystem targetSrs, 
    out SpatialReferenceSystemTransformation value)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| targetSrs | SpatialReferenceSystem | آخر `SpatialReferenceSystem`. |
| القيمة | SpatialReferenceSystemTransformation& | عندما تُرجع هذه الطريقة `true`، يحتوي على تحويل؛ وإلا، يحتوي على `null`. |

### قيمة الإرجاع

تحويل من هذا `SpatialReferenceSystem` إلى `SpatialReferenceSystem` آخر.

`true` إذا تم إنشاء التحويل بنجاح؛ `false` خلاف ذلك.

### انظر أيضًا

* method [CreateTransformationTo](../createtransformationto/)
* class [SpatialReferenceSystemTransformation](../../spatialreferencesystemtransformation/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



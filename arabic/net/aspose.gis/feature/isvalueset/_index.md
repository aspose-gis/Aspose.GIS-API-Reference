---
title: "Feature.IsValueSet"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Feature. تتحقق مما إذا تم تعيين قيمة السمة في هذه الميزة."
type: docs
weight: 90
url: /ar/net/aspose.gis/feature/isvalueset/
---
## Feature.IsValueSet method

يتحقق مما إذا كانت قيمة السمة مضبوطة في هذه الميزة.

```csharp
public bool IsValueSet(string attributeName)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| attributeName | String | اسم السمة. |

### قيمة الإرجاع

`true` إذا تم تعيين قيمة السمة المحددة؛ وإلا `false`.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | السمة غير مقفلة. |
| ArgumentException | السمة بهذا الاسم غير موجودة في هذه الطبقة. |
| ArgumentNullException | اسم الخاصية هو `null`. |

### انظر أيضًا

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



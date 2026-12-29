---
title: "FeatureAttribute.DefaultValue"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "خاصية FeatureAttribute. تحصل أو تعيّن قيمة للسمة تشير إلى بيانات مفقودة"
type: docs
weight: 50
url: /ar/net/aspose.gis/featureattribute/defaultvalue/
---
## FeatureAttribute.DefaultValue property

يحصل على أو يضبط قيمة للسمّة، تشير إلى بيانات مفقودة.

```csharp
public object DefaultValue { get; set; }
```

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | الخاصية مقفلة. |
| InvalidOperationException | السمة لا تسمح بقيم `null`. |

## ملاحظات

هذه هي القيمة التي تمثل قطعة مفقودة من المعلومات، عندما لا تسمح السمة بقيمة `null`. بالنسبة للسمات التي تسمح بقيم `null` ([`CanBeNull`](../canbenull/) == `true`)، تكون `DefaultValue` هي `null` ما لم يتم تغييرها صراحةً.

### انظر أيضًا

* class [FeatureAttribute](../)
* namespace [Aspose.Gis](../../featureattribute/)
* assembly [Aspose.GIS](../../../)



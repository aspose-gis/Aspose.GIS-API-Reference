---
title: "Rule.CreateFilterRule"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Rule. تنشئ قاعدة جديدة تطبق رمزًا على العنصر كلما اجتاز الفلتر"
type: docs
weight: 20
url: /ar/net/aspose.gis.rendering.symbolizers/rule/createfilterrule/
---
## Rule.CreateFilterRule method

ينشئ قاعدة جديدة تطبق symbolizer على الميزة كلما مرت الفلتر.

```csharp
public static Rule CreateFilterRule(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| تصفية | Func`2 | يحدد متى يجب استخدام الرموز. |
| symbolizer | VectorSymbolizer | الرمز لتطبيقه. |

### قيمة الإرجاع

الكائن Rule الجديد.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المرشح هو `null`. |

### انظر أيضًا

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [Rule](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rule/)
* assembly [Aspose.GIS](../../../)



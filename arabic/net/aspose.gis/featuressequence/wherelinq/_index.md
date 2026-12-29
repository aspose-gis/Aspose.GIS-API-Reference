---
title: "FeaturesSequence.WhereLinq"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة FeaturesSequence. دمج معايير الاختيار في استعلام واحد باستخدام linq"
type: docs
weight: 110
url: /ar/net/aspose.gis/featuressequence/wherelinq/
---
## FeaturesSequence.WhereLinq method

دمج معايير الاختيار في استعلام واحد باستخدام linq.

```csharp
public virtual FeaturesSequence WhereLinq(Func<Feature, bool> filteringPredicate)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| filteringPredicate | Func`2 | دالة لامبدا للتصفية. |

### قيمة الإرجاع

الميزات ذات قيمة السمة التي تلبي شروط الاختيار.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| NullReferenceException | إذا كان تسلسل الأساس `null` أو كان الشرط `null`. |

### انظر أيضًا

* class [Feature](../../feature/)
* class [FeaturesSequence](../)
* namespace [Aspose.Gis](../../featuressequence/)
* assembly [Aspose.GIS](../../../)



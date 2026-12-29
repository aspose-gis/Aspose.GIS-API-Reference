---
title: "Feature.GetValuesDump"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Feature. تُرجع القيم لجميع السمات في مصفوفة. يُنصح باستخدام طريقة GetValues لتجنب تخصيص ذاكرة إضافي."
type: docs
weight: 60
url: /ar/net/aspose.gis/feature/getvaluesdump/
---
## Feature.GetValuesDump method

تُرجع القيم لجميع السمات في مصفوفة. يُنصح باستخدام طريقة [`GetValues`](../getvalues/) لتجنب تخصيص ذاكرة إضافي.

```csharp
public object[] GetValuesDump(object defaultValue = null)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| defaultValue | Object | القيمة التي يجب إرجاعها إذا كانت قيمة السمة مفقودة (غير محددة). القيمة الافتراضية هي `null`. يُنصح باستخدام 'DBNull.Value' للفصل بين القيم 'unset' و '`null`'. |

### قيمة الإرجاع

مصفوفة جديدة يتم نسخ قيم السمات إليها.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | المعامل هو `null`. |
| InvalidOperationException | السمة غير مقفلة. |

## ملاحظات

يتم نسخ سمات القيم للميزة إلى مصفوفة القيم التي يتم تمريرها كمعامل. بالنسبة للسمات التي قيمتها غير محددة، يتم إرجاع معامل 'unsetValue' المحدد.

### انظر أيضًا

* class [Feature](../)
* namespace [Aspose.Gis](../../feature/)
* assembly [Aspose.GIS](../../../)



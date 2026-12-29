---
title: "NumericFormat.General"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة NumericFormat. تقوم بتحويل رقم إلى الشكل الأكثر اختصارًا إما بالنقطة الثابتة أو بالصيغة العلمية اعتمادًا على نوع الرقم وما إذا كان محدد الدقة موجودًا. يوصى باستخدامه"
type: docs
weight: 30
url: /ar/net/aspose.gis/numericformat/general/
---
## NumericFormat.General method

يقوم بتحويل رقم إلى الشكل الأكثر اختصارًا إما بنقطة ثابتة أو بصيغة علمية، اعتمادًا على نوع الرقم وما إذا كان محدد الدقة موجودًا. يُنصح باستخدامه.

```csharp
public static NumericFormat General(int precision = 0)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| دقة | Int32 | تحدد الدقة الحد الأقصى لعدد الأرقام ذات الدلالة التي يمكن أن تظهر في سلسلة النتيجة. إذا كانت الدقة صفرًا، يتم استخدام القيمة "15". الحد الأقصى المتاح للدقة هو "17". |

### قيمة الإرجاع

محدد الصيغة العامة.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | عدد الأرقام ذات الدلالة أقل من 0 أو أكثر من 17. |

## ملاحظات

يقوم الكود داخليًا بإنشاء سلاسل أرقام لـ WKT عبر: coordinate.ToString("G", CultureInfo.InvariantCulture).

### انظر أيضًا

* class [NumericFormat](../)
* namespace [Aspose.Gis](../../numericformat/)
* assembly [Aspose.GIS](../../../)



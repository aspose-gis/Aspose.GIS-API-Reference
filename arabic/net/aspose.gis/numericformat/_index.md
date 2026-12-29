---
title: "الفئة NumericFormat"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "الفئة Aspose.Gis.NumericFormat. تُستخدم NumericFormat لتنسيق الأنواع العددية الشائعة في النص"
type: docs
weight: 3440
url: /ar/net/aspose.gis/numericformat/
---
## NumericFormat class

`NumericFormat` تُستخدم لتنسيق الأنواع العددية الشائعة في النص.

```csharp
public abstract class NumericFormat
```

## الخصائص

| الاسم | الوصف |
| --- | --- |
| static [RoundTrip](../../aspose.gis/numericformat/roundtrip/) { get; } | يقوم بالتحويل ويحاول ضمان أن القيمة الرقمية التي تم تحويلها إلى سلسلة يتم تحليلها مرة أخرى إلى نفس القيمة الرقمية. |

## الطرق

| الاسم | الوصف |
| --- | --- |
| static [Flat](../../aspose.gis/numericformat/flat/)(int) | يقوم بتحويل رقم إلى نص بنقطة ثابتة دون استخدام الصيغة العلمية. |
| static [General](../../aspose.gis/numericformat/general/)(int) | يقوم بتحويل رقم إلى الشكل الأكثر اختصارًا إما بنقطة ثابتة أو بصيغة علمية، اعتمادًا على نوع الرقم وما إذا كان محدد الدقة موجودًا. يُنصح باستخدامه. |

## ملاحظات

هناك ثلاثة أنواع من `NumericFormat`: عام - بنقطة ثابتة أو بصيغة علمية. بعض الأرقام ذات أهمية. جولة-عودة - بنقطة ثابتة أو بصيغة علمية. الحد الأقصى للأرقام ذات أهمية. مسطح - بنقطة ثابتة. بعض الأرقام ذات أهمية. يمكن تعيين `NumericFormat` إلى [`IGeometry`](../../aspose.gis.geometries/igeometry/) عبر [`AsText`](../../aspose.gis.geometries/igeometry/astext/) لتحديد تنسيق الأرقام عند تحويل الهندسة إلى تمثيل النص المعروف (WKT).

### انظر أيضًا

* namespace [Aspose.Gis](../../aspose.gis/)
* assembly [Aspose.GIS](../../)



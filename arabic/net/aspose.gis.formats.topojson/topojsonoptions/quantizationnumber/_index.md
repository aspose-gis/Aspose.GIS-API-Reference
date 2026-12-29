---
title: "TopoJsonOptions.QuantizationNumber"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "خاصية TopoJsonOptions. تحدد رقم التكميم لاستخدامه لتكميم الإحداثيات و deltaencode الأقواس في TopoJSON الناتج"
type: docs
weight: 50
url: /ar/net/aspose.gis.formats.topojson/topojsonoptions/quantizationnumber/
---
## TopoJsonOptions.QuantizationNumber property

يحدد رقم التكميم لاستخدامه في تكميم الإحداثيات وترميز دلتا للأقواس في TopoJSON الناتج.

```csharp
public int? QuantizationNumber { get; set; }
```

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | الوسيط أقل من اثنين. |

## ملاحظات

هذا خيار كتابة - لا يؤثر على القراءة. هذا الخيار غير متوافق مع [`Transform`](../transform/) - لا يمكن أن يكون أحد هذين الخيارين غير `null`. إذا لم يكن هذا `null` - يتم تكميم إحداثيات TopoJSON الناتجة وتشفير الأقواس بطريقة delta باستخدام رقم التكميم المحدد. رقم التكميم يحدد الحد الأقصى لعدد القيم القابلة للتعبير عنها لكل بُعد في الإحداثيات المكمّمة الناتجة؛ عادةً ما يُختار أساس عشرة. القيمة الافتراضية هي `null`.

### انظر أيضًا

* class [TopoJsonOptions](../)
* namespace [Aspose.Gis.Formats.TopoJson](../../topojsonoptions/)
* assembly [Aspose.GIS](../../../)



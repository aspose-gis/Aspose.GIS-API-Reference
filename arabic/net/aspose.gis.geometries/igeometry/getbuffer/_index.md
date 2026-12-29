---
title: "IGeometry.GetBuffer"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. تحسب منطقة عازلة حول هذا الشكل الهندسي"
type: docs
weight: 200
url: /ar/net/aspose.gis.geometries/igeometry/getbuffer/
---
## IGeometry.GetBuffer method

يحسب منطقة عازلة حول هذه الهندسة.

```csharp
public IGeometry GetBuffer(double distance, int quadrantSegments = 30)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| distance | Double | عرض منطقة العازلة (بوحدات الإشارة المكانية). |
| quadrantSegments | Int32 | عدد القطاعات المستخدمة لتقريب انحناء بزاوية 90 درجة. كلما زاد هذا العدد، كان التقريب للمنحنيات أفضل. القيمة الافتراضية هي 30. |

### قيمة الإرجاع

شكل هندسي يمثل جميع النقاط التي تقع ضمن مسافة محددة من هذا الشكل الهندسي. نوع النتيجة يكون إما [`Null`](../../geometry/null/)، أو [`IPolygon`](../../ipolygon/)، أو [`IMultiPolygon`](../../imultipolygon/).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |
| ArgumentOutOfRangeException | عدد قطاعات الربع أقل من أو يساوي 0. |

### انظر أيضًا

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



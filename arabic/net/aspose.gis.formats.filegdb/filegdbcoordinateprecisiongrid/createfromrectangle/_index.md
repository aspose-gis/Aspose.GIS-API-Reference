---
title: "FileGdbCoordinatePrecisionGrid.CreateFromRectangle"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة FileGdbCoordinatePrecisionGrid. تنشئ FileGdbCoordinatePrecisionGrid جديدة بحيث تكون جميع القيم داخل مستطيل قابلة للتمثيل"
type: docs
weight: 20
url: /ar/net/aspose.gis.formats.filegdb/filegdbcoordinateprecisiongrid/createfromrectangle/
---
## FileGdbCoordinatePrecisionGrid.CreateFromRectangle method

ينشئ `FileGdbCoordinatePrecisionGrid` جديد بحيث يمكن تمثيل جميع القيم داخل مستطيل.

```csharp
public static FileGdbCoordinatePrecisionGrid CreateFromRectangle(IPoint p1, IPoint p2)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| p1 | IPoint | زاوية واحدة من المستطيل. |
| p2 | IPoint | الزاوية المقابلة للمستطيل. يجب أن تكون ذات أبعاد مماثلة لـ *p1*. |

### قيمة الإرجاع

الـ `FileGdbCoordinatePrecisionGrid` بحيث تكون جميع القيم داخل مستطيل قابلة للتمثيل. القيم خارج المستطيل غير قابلة للتمثيل، لذا يجب أن تكون جميع الإحداثيات التي ستُكتب إلى طبقة FileGDB داخل المستطيل.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | *p1* و *p2* لا يشكلان مستطيلًا صالحًا غير فارغ: *p1* أو *p2* فارغ. علم 'HasZ' الخاص بـ *p1* لا يساوي علم 'HasZ' الخاص بـ *p2*'HasM' الخاص بـ *p1* لا يساوي علم 'HasM' الخاص بـ *p2* إحداثية 'X' لـ *p1* مساوية لإحداثية 'X' لـ *p2* إحداثية 'Y' لـ *p1* مساوية لإحداثية 'Y' لـ *p2* إحداثية 'Z' لـ *p1* مساوية لإحداثية 'Z' لـ *p2* إحداثية 'M' لـ *p1* مساوية لإحداثية 'M' لـ *p2* أي إحداثية هي NaN أو لا نهائية. |

### انظر أيضًا

* interface [IPoint](../../../aspose.gis.geometries/ipoint/)
* class [FileGdbCoordinatePrecisionGrid](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdbcoordinateprecisiongrid/)
* assembly [Aspose.GIS](../../../)



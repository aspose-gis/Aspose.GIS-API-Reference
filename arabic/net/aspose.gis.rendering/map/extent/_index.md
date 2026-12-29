---
title: "Map.Extent"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "خاصية الخريطة. تحدد حدود الخريطة التي سيتم عرضها. إذا تم تعيينها إلى `null` يتم حساب الامتداد أثناء العرض لتضمين جميع الأشكال في جميع الطبقات"
type: docs
weight: 40
url: /ar/net/aspose.gis.rendering/map/extent/
---
## Map.Extent property

يحدد حدود الخريطة للعرض. إذا تم تعيينه إلى `null`، يتم حساب الامتداد أثناء العرض لتضمين جميع الأشكال الهندسية في جميع الطبقات.

```csharp
public Extent Extent { get; set; }
```

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentException | [`IsValid`](../../../aspose.gis/extent/isvalid/) هو `false`. [`Width`](../../../aspose.gis/extent/width/) أقل أو يساوي الصفر. [`Height`](../../../aspose.gis/extent/height/) أقل أو يساوي الصفر. [`SpatialReferenceSystem`](../../../aspose.gis/extent/spatialreferencesystem/) هو `null`. |

## ملاحظات

إذا لم يكن نظام الإسناد المكاني للامتداد مساويًا لنظام الإسناد المكاني للخريطة، يتم تحويل الامتداد إلى نظام الإسناد المكاني الهدف أثناء العرض.

### انظر أيضًا

* class [Extent](../../../aspose.gis/extent/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)



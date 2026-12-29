---
title: "SpatialReferenceSystem.CreateVertical"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة SpatialReferenceSystem. إنشاء SRS عمودي"
type: docs
weight: 390
url: /ar/net/aspose.gis.spatialreferencing/spatialreferencesystem/createvertical/
---
## SpatialReferenceSystem.CreateVertical method

إنشاء SRS عمودية.

```csharp
public static VerticalSpatialReferenceSystem CreateVertical(string name, 
    VerticalDatum verticalDatum, Unit verticalUnit = null, Axis verticalAxis = null, 
    Identifier identifier = null)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| الاسم | String | اسم SRS. إذا كان `null`. |
| verticalDatum | VerticalDatum | Datum لاستخدامه في SRS. |
| verticalUnit | Unit | الوحدة المستخدمة في SRS. إذا كان `null`، سيتم استخدام [`Meter`](../../unit/meter/). |
| verticalAxis | محور | محور باتجاه "up" أو "down"، لاستخدامه في SRS. إذا كان `null`، سيتم استخدام محور باتجاه up. |
| معرف | معرف | Identifier، الذي سيتم إرفاقه بـ SRS. إرفاق Identifier لن يغيّر معلمات SRS الأخرى. الأمر متروك لك لضمان توافق Identifier ومعلمات SRS. |

### قيمة الإرجاع

SRS عمودي جديد.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | الاتجاه *verticalAxis* ليس up أو down. |
| ArgumentNullException | بعض المعلمات المطلوبة هي null. |

### انظر أيضًا

* class [VerticalSpatialReferenceSystem](../../verticalspatialreferencesystem/)
* class [VerticalDatum](../../verticaldatum/)
* class [Unit](../../unit/)
* class [Axis](../../axis/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



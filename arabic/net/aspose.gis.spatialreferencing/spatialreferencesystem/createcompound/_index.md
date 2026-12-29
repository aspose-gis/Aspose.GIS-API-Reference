---
title: "SpatialReferenceSystem.CreateCompound"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة SpatialReferenceSystem. إنشاء نظام إسناد مكاني مركب"
type: docs
weight: 340
url: /ar/net/aspose.gis.spatialreferencing/spatialreferencesystem/createcompound/
---
## SpatialReferenceSystem.CreateCompound method

إنشاء SRS مركب.

```csharp
public static CompoundSpatialReferenceSystem CreateCompound(string name, 
    SpatialReferenceSystem head, SpatialReferenceSystem tail, Identifier identifier = null)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| الاسم | String | اسم النظام الجديد. |
| رأس | SpatialReferenceSystem | الجزء العلوي SRS من SRS الجديد. |
| الذيل | SpatialReferenceSystem | الجزء السفلي SRS من SRS الجديد. |
| معرف | معرف | Identifier، الذي سيتم إرفاقه بـ SRS. إرفاق Identifier لن يغيّر معلمات SRS الأخرى. الأمر متروك لك لضمان توافق Identifier ومعلمات SRS. |

### قيمة الإرجاع

SRS مركب جديد.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | أي وسيط غير *identifier* هو `null`. |
| InvalidOperationException | *head* أو *tail* هما SRS مركبان بحد ذاتهما. |

### انظر أيضًا

* class [CompoundSpatialReferenceSystem](../../compoundspatialreferencesystem/)
* class [Identifier](../../identifier/)
* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



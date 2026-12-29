---
title: "SpatialReferenceSystem.Validate"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة SpatialReferenceSystem. تحديد ما إذا كان هذا SRS صالحًا"
type: docs
weight: 240
url: /ar/net/aspose.gis.spatialreferencing/spatialreferencesystem/validate/
---
## SpatialReferenceSystem.Validate method

تحديد ما إذا كان هذا SRS صالحًا.

```csharp
public abstract bool Validate(out string errorMessage)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| errorMessage | String& | إذا أعادت الطريقة `false`، فهذا هو وصف عدم الصلاحية. |

### قيمة الإرجاع

`true` إذا كان SRS صالحًا، `false` خلاف ذلك.

## ملاحظات

يجب أن يحتوي SRS صالح على إهليلج صالح. - يجب أن يحتوي Geographic SRS على محور East/West واحد بالضبط، ومحور North/South واحد بالضبط، ومحور Up/Down اختياري (المحور الاختياري موجود عندما يكون Geographic SRS مركبًا من SRS جغرافي ثنائي الأبعاد وSRS عمودي). - يجب أن يحتوي Projected SRS على محور East/West واحد بالضبط، ومحور North/South واحد بالضبط، ومحور Up/Down اختياري (المحور الاختياري موجود عندما يكون Projected SRS مركبًا من SRS جغرافي ثنائي الأبعاد وSRS عمودي). - يجب أن يحتوي Geocentric SRS على محور East/West واحد بالضبط، ومحور North/South واحد بالضبط ومحور Other واحد بالضبط. - يجب أن يحتوي Vertical SRS على محور Up/Down واحد بالضبط. - يجب أن يحتوي Local SRS على محور واحد على الأقل. اتجاهات المحاور لا تقاس بالمتر. - يجب أن يكون Compound SRS مزيجًا من Geographic/Projected صالح وVertical SRS صالح.

### انظر أيضًا

* class [SpatialReferenceSystem](../)
* namespace [Aspose.Gis.SpatialReferencing](../../spatialreferencesystem/)
* assembly [Aspose.GIS](../../../)



---
title: "FileGdbOptions.EnsureValidCoordinatesRange"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "خاصية FileGdbOptions. ما إذا كان يجب أن تكون الإحداثيات ضمن النطاق الصالح"
type: docs
weight: 30
url: /ar/net/aspose.gis.formats.filegdb/filegdboptions/ensurevalidcoordinatesrange/
---
## FileGdbOptions.EnsureValidCoordinatesRange property

ما إذا كانت الإحداثيات يجب أن تكون ضمن النطاق الصالح.

```csharp
public bool EnsureValidCoordinatesRange { get; set; }
```

## ملاحظات

هذا خيار إنشاء ولا يؤثر على القراءة والتحرير. إذا تم تعيينه إلى `true` سيتم رمي استثناء عند محاولة كتابة إحداثي بقيم خارج النطاق الصالح. إذا تم تعيينه إلى `false` سيُكتب هذا الإحداثي بصمت. يتم تعريف النطاق الصالح بواسطة [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/). راجع توثيق [`CoordinatePrecisionGrid`](../coordinateprecisiongrid/) لقراءة كيفية تحديد النطاق الصالح من شبكة دقة الإحداثيات. القيمة الافتراضية هي `false`.

### انظر أيضًا

* class [FileGdbOptions](../)
* namespace [Aspose.Gis.Formats.FileGdb](../../filegdboptions/)
* assembly [Aspose.GIS](../../../)



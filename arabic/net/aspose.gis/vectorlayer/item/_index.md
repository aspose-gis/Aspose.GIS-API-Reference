---
title: "VectorLayer.Item"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "خاصية VectorLayer. تحصل على الـFeature عند الفهرس المحدد"
type: docs
weight: 70
url: /ar/net/aspose.gis/vectorlayer/item/
---
## VectorLayer indexer

يحصل على [`Feature`](../../feature/) عند الفهرس المحدد.

```csharp
public virtual Feature this[int index] { get; }
```

| معامل | الوصف |
| --- | --- |
| الفهرس | فهرس الميزة. |

### Property Value

الـ[`Feature`](../../feature/).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | يتم إلقاؤه إذا تم فتح الطبقة للكتابة فقط. |
| ArgumentOutOfRangeException | الفهرس خارج النطاق. |
| [GisException](../../gisexception/) | خطأ في قراءة الميزة من الملف. |
| IOException | حدث خطأ في الإدخال/الإخراج. |

### انظر أيضًا

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



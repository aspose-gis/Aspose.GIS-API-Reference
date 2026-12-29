---
title: "Map.Render"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Map. تُصَيِّر الخريطة إلى ملف."
type: docs
weight: 140
url: /ar/net/aspose.gis.rendering/map/render/
---
## Render(string, Renderer) {#render_1}

يصوّر الخريطة في ملف.

```csharp
public void Render(string outputPath, Renderer renderer)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| outputPath | String | المسار إلى ملف الإخراج. |
| renderer | Renderer | المُظهر للاستخدام. |

### انظر أيضًا

* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)

---

## Render(AbstractPath, Renderer) {#render}

يصوّر الخريطة في ملف.

```csharp
public void Render(AbstractPath outputPath, Renderer renderer)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| outputPath | AbstractPath | المسار إلى ملف الإخراج. |
| renderer | Renderer | المُظهر للاستخدام. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | أي وسيط `null`. |
| IOException | حدث خطأ في الإدخال/الإخراج. |
| [GisException](../../../aspose.gis/gisexception/) | خطأ أثناء معالجة أو قراءة بيانات نظام المعلومات الجغرافية (GIS). |

### انظر أيضًا

* class [AbstractPath](../../../aspose.gis/abstractpath/)
* class [Renderer](../../renderer/)
* class [Map](../)
* namespace [Aspose.Gis.Rendering](../../map/)
* assembly [Aspose.GIS](../../../)



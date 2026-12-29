---
title: "Extent.Grow"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Extent. توسع هذا النطاق بحيث يشمل المعامل."
type: docs
weight: 160
url: /ar/net/aspose.gis/extent/grow/
---
## Grow(Extent) {#grow}

يوسع هذا النطاق ليشمل الوسيط.

```csharp
public void Grow(Extent extent)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| مدى | مدى | نطاق آخر. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |
| ArgumentException | [`SpatialReferenceSystem`](../spatialreferencesystem/) لهذا النطاق والوسيط كلاهما ليسا `null` ولا يساويان بعضهما البعض. |

## ملاحظات

إذا كان [`SpatialReferenceSystem`](../spatialreferencesystem/) لهذا الـ SRS هو `null` فسيتم تحديثه بـ SRS الخاص بالمعامل.

### انظر أيضًا

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)

---

## Grow(double, double) {#grow_1}

يوسع هذا النطاق ليشمل النقطة المحددة.

```csharp
public void Grow(double x, double y)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| x | Double | إحداثي X لتضمينه. |
| y | Double | إحداثي Y لتضمينه. |

### انظر أيضًا

* class [Extent](../)
* namespace [Aspose.Gis](../../extent/)
* assembly [Aspose.GIS](../../../)



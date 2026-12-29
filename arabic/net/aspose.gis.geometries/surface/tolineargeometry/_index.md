---
title: "Surface.ToLinearGeometry"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Surface. تحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام التسامح الافتراضي"
type: docs
weight: 40
url: /ar/net/aspose.gis.geometries/surface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry_2}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` الافتراضية.

```csharp
public IPolygon ToLinearGeometry()
```

### قيمة الإرجاع

[`IPolygon`](../../ipolygon/) التي تقرب أو تعادل هذا `ISurface`. هذا هو المكافئ لـ [`ToLinearGeometry`](../../isurface/tolineargeometry/) مع `tolerance` الافتراضي. قيمة `tolerance` الافتراضية تعتمد على [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) لهذه الهندسة: بالنسبة إلى نظام الإسناد المكاني (SRS) المُسقَّط يكون التسامح 0.001 متر (بوحدات SRS) بالنسبة إلى نظام الإسناد المكاني الجغرافي يكون التسامح `1e-5` درجة (بوحدات SRS) بالنسبة إلى نظام إسناد مكاني غير معروف يكون التسامح `1e-5` للمزيد من التفاصيل حول التحويلات المطبقة راجع مواصفات [`ToLinearGeometry`](../../isurface/tolineargeometry/).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_3}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` المحددة.

```csharp
public IPolygon ToLinearGeometry(double tolerance)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| التسامح | Double | قيمة `tolerance` المستخدمة. النتيجة مضمونة أن تكون أقل من `tolerance` بعيدًا عن الهندسة المنحنية، ما لم يتجاوز عدد النقاط المطلوبة لتقويم الهندسة الحد الأقصى لكل ربع، وهو حاليًا يساوي 10000 نقطة. |

### قيمة الإرجاع

كائن [`IPolygon`](../../ipolygon/) يقترب أو يعادل هذا `ISurface`: إذا كان هذا الكائن هو [`IPolygon`](../../ipolygon/) نفسه فإن النتيجة تعادل هذا الكائن. إذا لم يكن هذا الكائن هو [`IPolygon`](../../ipolygon/) فإنه يتم تقويمه ويتم إنشاء [`IPolygon`](../../ipolygon/).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` أصغر من أو يساوي `0`. |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [IPolygon](../../ipolygon/)
* class [Surface](../)
* namespace [Aspose.Gis.Geometries](../../surface/)
* assembly [Aspose.GIS](../../../)



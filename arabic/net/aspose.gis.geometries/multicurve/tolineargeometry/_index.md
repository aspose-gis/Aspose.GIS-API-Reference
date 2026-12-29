---
title: "MultiCurve.ToLinearGeometry"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة MultiCurve. تحصل على نسخة تقريبية أو مكافئة غير منحنية لهذا الشكل الهندسي باستخدام التسامح المحدد"
type: docs
weight: 70
url: /ar/net/aspose.gis.geometries/multicurve/tolineargeometry/
---
## ToLinearGeometry(double) {#tolineargeometry_5}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` المحددة.

```csharp
public IMultiLineString ToLinearGeometry(double tolerance)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| التسامح | Double | قيمة `tolerance` المستخدمة. النتيجة مضمونة أن تكون أقل من `tolerance` بعيدًا عن الهندسة المنحنية، ما لم يتجاوز عدد النقاط المطلوبة لتقويم الهندسة الحد الأقصى لكل ربع، وهو حاليًا يساوي 10000 نقطة. |

### قيمة الإرجاع

‏[`IMultiLineString`](../../imultilinestring/) التي تقرب أو تعادل هذا [`IMultiCurve`](../../imulticurve/): إذا كان هذا الكائن هو نفسه [`IMultiLineString`](../../imultilinestring/) فإن النتيجة تعادل هذا الكائن. إذا لم يكن هذا الكائن [`IMultiLineString`](../../imultilinestring/) - يتم تحويل جميع المنحنيات إلى خطوط وتُنشأ `IMultiLineString` جديدة

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` أصغر من أو يساوي `0`. |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry() {#tolineargeometry_4}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` الافتراضية.

```csharp
public IMultiLineString ToLinearGeometry()
```

### قيمة الإرجاع

‏[`IMultiLineString`](../../imultilinestring/) التي تقرب أو تعادل هذا [`IMultiCurve`](../../imulticurve/). هذه هي المكافئة لـ [`ToLinearGeometry`](../../imulticurve/tolineargeometry/) مع `tolerance` الافتراضية. قيمة `tolerance` الافتراضية تعتمد على [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) لهذا الشكل الهندسي: بالنسبة إلى نظام الإحداثيات الإسقاطي (SRS) يكون التسامح 0.001 متر (بوحدات SRS). بالنسبة إلى نظام الإحداثيات الجغرافي (SRS) يكون التسامح `1e-5` درجة (بوحدات SRS). بالنسبة إلى نظام إحداثيات غير معروف يكون التسامح `1e-5`. لمزيد من التفاصيل حول التحويلات المطبقة راجع مواصفات [`ToLinearGeometry`](../../imulticurve/tolineargeometry/).

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [IMultiLineString](../../imultilinestring/)
* class [MultiCurve](../)
* namespace [Aspose.Gis.Geometries](../../multicurve/)
* assembly [Aspose.GIS](../../../)



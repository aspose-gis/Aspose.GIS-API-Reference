---
title: "ICurve.ToLinearGeometry"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة ICurve. يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذا الشكل الهندسي باستخدام التسامح الافتراضي"
type: docs
weight: 50
url: /ar/net/aspose.gis.geometries/icurve/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` الافتراضية.

```csharp
public ILineString ToLinearGeometry()
```

### قيمة الإرجاع

ـ[`ILineString`](../../ilinestring/) الذي يقترب أو يعادل هذا المنحنى. هذا هو المكافئ لـ `ToLinearGeometry` مع `tolerance` الافتراضي. قيمة `tolerance` الافتراضية تعتمد على [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) لهذا الشكل الهندسي: بالنسبة إلى نظام الإحداثيات الإسقاطي (Projected SRS) يكون التسامح 0.001 متر (بوحدات النظام). بالنسبة إلى نظام الإحداثيات الجغرافي (Geographic SRS) يكون التسامح `1e-5` درجة (بوحدات النظام). بالنسبة إلى نظام إحداثيات غير معروف يكون التسامح `1e-5`. لمزيد من التفاصيل حول التحويلات المطبقة راجع مواصفات `ToLinearGeometry`.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [ILineString](../../ilinestring/)
* interface [ICurve](../)
* namespace [Aspose.Gis.Geometries](../../icurve/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` المحددة.

```csharp
public ILineString ToLinearGeometry(double tolerance)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| التسامح | Double | قيمة `tolerance` المستخدمة. النتيجة مضمونة أن تكون أقل من `tolerance` بعيدًا عن الهندسة المنحنية، ما لم يتجاوز عدد النقاط المطلوبة لتقويم الهندسة الحد الأقصى لكل ربع، وهو حاليًا يساوي 10000 نقطة. |

### قيمة الإرجاع

A [`ILineString`](../../ilinestring/) that approximates or equivalent to this curve:  If this object is [`ILineString`](../../ilinestring/) itself the result is equivalent to this object If this object is [`ICircularString`](../../icircularstring/) the result is the circular string linearized with the specified *tolerance* If this object is [`ICompoundCurve`](../../icompoundcurve/) - all curves from it are linearized and then joined into [`ILineString`](../../ilinestring/)

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` أصغر من أو يساوي `0`. |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [ILineString](../../ilinestring/)
* interface [ICurve](../)
* namespace [Aspose.Gis.Geometries](../../icurve/)
* assembly [Aspose.GIS](../../../)



---
title: "IGeometry.ToLinearGeometry"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذا الشكل باستخدام التسامح الافتراضي"
type: docs
weight: 350
url: /ar/net/aspose.gis.geometries/igeometry/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` الافتراضية.

```csharp
public IGeometry ToLinearGeometry()
```

### قيمة الإرجاع

شكل لا يحتوي على أية أشكال منحنية. هذا ما يعادل `ToLinearGeometry` مع `tolerance` الافتراضي. يتم تعريف `tolerance` الافتراضي بواسطة [`SpatialReferenceSystem`](../spatialreferencesystem/) لهذا الشكل:  بالنسبة إلى نظام الإسناد المكاني (SRS) المُسقَّط يكون التسامح 0.001 متر (بوحدات SRS)  بالنسبة إلى نظام الإسناد المكاني الجغرافي يكون التسامح `1e-5` درجة (بوحدات SRS)  بالنسبة إلى نظام إسناد مكاني غير معروف يكون التسامح `1e-5` للحصول على مزيد من التفاصيل حول التحويلات المطبقة راجع مواصفات `ToLinearGeometry`.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` المحددة.

```csharp
public IGeometry ToLinearGeometry(double tolerance)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| التسامح | Double | `tolerance` المطلوب استخدامه. النتيجة مضمونة أن تكون أقل من `tolerance` بعيدًا عن الشكل المنحني، ما لم يتجاوز عدد النقاط المطلوبة لتقويم الشكل الحد الأقصى لكل ربع وهو حاليًا يساوي 10000 نقطة. |

### قيمة الإرجاع

شكل لا يحتوي على أية أشكال منحنية. التحويلات التالية تُطبق: يتم تحويل CircularStrings إلى خطوط مستقيمة (تحويل إلى LineStrings مع *tolerance* المحدد) يتم دمج CompoundCurves في `LineString`s يتم تحويل CurvePolygons إلى Polygons يتم تحويل MultiCurves إلى MultiLineStrings يتم تحويل MultiSurfaces إلى MultiPolygons  نتيجة لذلك، تكون قيمة [`HasCurveGeometry`](../hascurvegeometry/) للشكل الناتج `false`.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` أصغر من أو يساوي `0`. |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



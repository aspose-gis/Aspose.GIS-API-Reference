---
title: "IMultiSurface.ToLinearGeometry"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IMultiSurface. يحصل على نسخة تقريبية أو مكافئة غير منحنية من هذه الهندسة باستخدام التسامح الافتراضي"
type: docs
weight: 20
url: /ar/net/aspose.gis.geometries/imultisurface/tolineargeometry/
---
## ToLinearGeometry() {#tolineargeometry}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` الافتراضية.

```csharp
public IMultiPolygon ToLinearGeometry()
```

### قيمة الإرجاع

[`IMultiPolygon`](../../imultipolygon/) التي تقرب أو تعادل هذا [`IMultiSurface`](../). هذه هي المكافئة لـ `ToLinearGeometry` مع `tolerance` الافتراضي. قيمة `tolerance` الافتراضية تعتمد على [`SpatialReferenceSystem`](../../../aspose.gis.spatialreferencing/spatialreferencesystem/) لهذه الهندسة:  بالنسبة إلى نظام إسناد مكاني (SRS) مسقّط يكون التسامح 0.001 متر (بوحدات SRS)  بالنسبة إلى نظام إسناد مكاني جغرافي يكون التسامح `1e-5` درجة (بوحدات SRS)  بالنسبة إلى نظام إسناد مكاني غير معروف يكون التسامح `1e-5` للحصول على مزيد من التفاصيل حول التحويلات المطبقة راجع مواصفات `ToLinearGeometry`.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)

---

## ToLinearGeometry(double) {#tolineargeometry_1}

يحصل على نسخة تقريبية أو مكافئة غير منحنية لهذه الهندسة باستخدام `tolerance` المحددة.

```csharp
public IMultiPolygon ToLinearGeometry(double tolerance)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| التسامح | Double | قيمة `tolerance` المستخدمة. النتيجة مضمونة أن تكون أقل من `tolerance` بعيدًا عن الهندسة المنحنية، ما لم يتجاوز عدد النقاط المطلوبة لتقويم الهندسة الحد الأقصى لكل ربع، وهو حاليًا يساوي 10000 نقطة. |

### قيمة الإرجاع

[`IMultiPolygon`](../../imultipolygon/) التي تقرب أو تعادل هذا [`IMultiSurface`](../): إذا كان هذا الكائن هو نفسه [`IMultiPolygon`](../../imultipolygon/) فإن النتيجة تكون مكافئة لهذا الكائن. إذا لم يكن هذا الكائن [`IMultiPolygon`](../../imultipolygon/) - يتم تحويل جميع الأسطح إلى خطوط ويتم إنشاء `IMultiPolygon` جديد

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | `tolerance` أصغر من أو يساوي `0`. |
| InvalidOperationException | هذه الهندسة غير صالحة بطريقة تجعل العملية لا يمكن إكمالها. |

### انظر أيضًا

* interface [IMultiPolygon](../../imultipolygon/)
* interface [IMultiSurface](../)
* namespace [Aspose.Gis.Geometries](../../imultisurface/)
* assembly [Aspose.GIS](../../../)



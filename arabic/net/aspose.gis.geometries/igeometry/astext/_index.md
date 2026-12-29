---
title: "IGeometry.AsText"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة IGeometry. تُحوّل هذا الشكل الهندسي إلى تمثيله بنص WellKnown Text"
type: docs
weight: 120
url: /ar/net/aspose.gis.geometries/igeometry/astext/
---
## AsText() {#astext}

يحوّل هذه الهندسة إلى تمثيل Well-Known Text الخاص بها.

```csharp
public string AsText()
```

### قيمة الإرجاع

تمثيل النص المعروف (Well-Known Text) لهذا الشكل الهندسي.

## ملاحظات

مخرجات هذه الطريقة تكون بنسخة Iso WKT.

### انظر أيضًا

* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant) {#astext_1}

يحوّل هذه الهندسة إلى تمثيل Well-Known Text الخاص بها.

```csharp
public string AsText(WktVariant variant)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| متغيّر | WktVariant | نسخة النص المعروف (Well-Known Text) للاستخدام. |

### قيمة الإرجاع

تمثيل النص المعروف (Well-Known Text) لهذا الشكل الهندسي.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| NotSupportedException | الشكل الهندسي غير مدعوم من نسخة WKT المطلوبة. الأشكال الهندسية التالية مدعومة فقط بنسخة Iso WKT: [`CircularString`](../../circularstring/)[`CompoundCurve`](../../compoundcurve/)[`CurvePolygon`](../../curvepolygon/)[`MultiCurve`](../../multicurve/)[`MultiSurface`](../../multisurface/) جميع الأشكال الهندسية الأخرى مدعومة بأي نسخة WKT. |
| ArgumentOutOfRangeException | *variant* ليس قيمة صالحة لـ [`WktVariant`](../../wktvariant/). |

### انظر أيضًا

* enum [WktVariant](../../wktvariant/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)

---

## AsText(WktVariant, NumericFormat) {#astext_2}

يحوّل هذه الهندسة إلى تمثيل Well-Known Text الخاص بها.

```csharp
public string AsText(WktVariant variant, NumericFormat format)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| متغيّر | WktVariant | نسخة النص المعروف (Well-Known Text) للاستخدام. |
| format | NumericFormat | تنسيق الإحداثيات للتحويل إلى سلسلة. راجع [`NumericFormat`](../../../aspose.gis/numericformat/) للحصول عليه. |

### قيمة الإرجاع

تمثيل النص المعروف (Well-Known Text) لهذا الشكل الهندسي.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| NotSupportedException | لا يمكن تمثيل Geometry في نسخة WKT المطلوبة. يحدث هذا حاليًا عندما يكون [`HasCurveGeometry`](../hascurvegeometry/) الخاص بالـ geometry هو `true` وتكون نسخة WKT هي SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* ليس قيمة صالحة لـ [`WktVariant`](../../wktvariant/). |

### انظر أيضًا

* enum [WktVariant](../../wktvariant/)
* class [NumericFormat](../../../aspose.gis/numericformat/)
* interface [IGeometry](../)
* namespace [Aspose.Gis.Geometries](../../igeometry/)
* assembly [Aspose.GIS](../../../)



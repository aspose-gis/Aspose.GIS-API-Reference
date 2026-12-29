---
title: "Geometry.AsText"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تُحوّل هذا الشكل الهندسي إلى تمثيله بنص WellKnown Text"
type: docs
weight: 130
url: /ar/net/aspose.gis.geometries/geometry/astext/
---
## AsText() {#astext}

يحوّل هذه الهندسة إلى تمثيل Well-Known Text الخاص بها.

```csharp
public string AsText()
```

### قيمة الإرجاع

تمثيل النص المعروف (Well-Known Text) لهذا الشكل الهندسي.

## ملاحظات

إخراج هذه الطريقة يكون بنسخة Iso WKT. التنسيق الرقمي الافتراضي هو [`General`](../../../aspose.gis/numericformat/general/) (بدقة "0").

### انظر أيضًا

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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
| NotSupportedException | لا يمكن تمثيل Geometry في نسخة WKT المطلوبة. يحدث هذا حاليًا عندما يكون [`HasCurveGeometry`](../hascurvegeometry/) الخاص بالـ geometry هو `true` وتكون نسخة WKT هي SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* ليس قيمة صالحة لـ [`WktVariant`](../../wktvariant/). |

## ملاحظات

التنسيق الرقمي الافتراضي هو [`General`](../../../aspose.gis/numericformat/general/) (بدقة "0").

### انظر أيضًا

* enum [WktVariant](../../wktvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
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
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



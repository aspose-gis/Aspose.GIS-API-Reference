---
title: "Geometry.AsBinary"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة Geometry. تُحوّل هذا الشكل إلى تمثيله الثنائي المعروف WellKnown Binary"
type: docs
weight: 110
url: /ar/net/aspose.gis.geometries/geometry/asbinary/
---
## AsBinary() {#asbinary}

يحوّل هذه الهندسة إلى تمثيل Well-Known Binary الخاص بها.

```csharp
public byte[] AsBinary()
```

### قيمة الإرجاع

تمثيل Well-Known Binary لهذا الشكل.

## ملاحظات

إخراج هذه الطريقة بصيغة Iso WKB variant.

### انظر أيضًا

* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)

---

## AsBinary(WkbVariant) {#asbinary_1}

يحوّل هذه الهندسة إلى تمثيل Well-Known Binary الخاص بها.

```csharp
public byte[] AsBinary(WkbVariant variant)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| متغيّر | WkbVariant | متغيّر Well-Known Binary للاستخدام. |

### قيمة الإرجاع

تمثيل Well-Known Binary لهذا الشكل.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| NotSupportedException | لا يمكن تمثيل Geometry في متغيّر WKB المطلوب. يحدث هذا حاليًا عندما يكون [`HasCurveGeometry`](../hascurvegeometry/) للشكل `true` ومتغيّر WKB هو SimpleFeatureAccessOutdated. |
| ArgumentOutOfRangeException | *variant* ليس متغيّرًا صالحًا لـ [`WkbVariant`](../../wkbvariant/). |

### انظر أيضًا

* enum [WkbVariant](../../wkbvariant/)
* class [Geometry](../)
* namespace [Aspose.Gis.Geometries](../../geometry/)
* assembly [Aspose.GIS](../../../)



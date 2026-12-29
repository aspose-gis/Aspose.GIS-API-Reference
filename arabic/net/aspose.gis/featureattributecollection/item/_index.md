---
title: "FeatureAttributeCollection.Item"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "FeatureAttributeCollection property. تحصل أو تعيّن الـ FeatureAttribute في الفهرس المحدد"
type: docs
weight: 30
url: /ar/net/aspose.gis/featureattributecollection/item/
---
## FeatureAttributeCollection indexer (1 of 2)

تحصل أو تعيّن الـ [`FeatureAttribute`](../../featureattribute/) في الفهرس المحدد.

```csharp
public FeatureAttribute this[int index] { get; set; }
```

| معامل | الوصف |
| --- | --- |
| الفهرس | الفهرس الصفري للخاصية التي سيتم الحصول عليها أو تعيينها. |

### قيمة الإرجاع

الخاصية في الفهرس المحدد.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentOutOfRangeException | الفهرس خارج النطاق. |
| InvalidOperationException | محاولة تعديل مجموعة مقفلة. |

### انظر أيضًا

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)

---

## FeatureAttributeCollection indexer (2 of 2)

تحصل أو تعيّن الـ [`FeatureAttribute`](../../featureattribute/) بالاسم المحدد.

```csharp
public FeatureAttribute this[string name] { get; }
```

| معامل | الوصف |
| --- | --- |
| الاسم | اسم الخصائص. |

### قيمة الإرجاع

الخاصية بالاسم المحدد، أو `null` إذا لم تُعثر عليها.

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | اسم الخاصية هو `null`. |

### انظر أيضًا

* class [FeatureAttribute](../../featureattribute/)
* class [FeatureAttributeCollection](../)
* namespace [Aspose.Gis](../../featureattributecollection/)
* assembly [Aspose.GIS](../../../)



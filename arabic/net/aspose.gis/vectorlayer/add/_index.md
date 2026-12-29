---
title: "VectorLayer.Add"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة VectorLayer. تضيف ميزة جديدة إلى الطبقة إذا كان Driver الخاص بـ VectorLayers يدعم ذلك"
type: docs
weight: 80
url: /ar/net/aspose.gis/vectorlayer/add/
---
## Add(Feature) {#add}

يضيف ميزة جديدة إلى الطبقة، إذا كان ذلك مدعومًا من قبل [`VectorLayer`](../) الخاص بـ [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| feature | Feature | الميزة المراد إضافتها. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | يُرمى إذا كانت الطبقة للقراءة فقط. |

### انظر أيضًا

* class [Feature](../../feature/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Feature, IFeatureStyle) {#add_1}

يضيف ميزة جديدة مع النمط المحدد إلى الطبقة، إذا كان ذلك مدعومًا من قبل [`VectorLayer`](../) الخاص بـ [`Driver`](../driver/).

```csharp
public virtual void Add(Feature feature, IFeatureStyle style)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| feature | Feature | الميزة المراد إضافتها. |
| style | IFeatureStyle | نمط الميزة. استخدم `null` للدلالة على عدم وجود نمط. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| InvalidOperationException | يُرمى إذا كانت الطبقة لا تدعم الأنماط أو كانت للقراءة فقط. |
| InvalidOperationException | يُرمى إذا كانت الطبقات القابلة للتحرير لا تدعم الأنماط. |
| ArgumentException | يتم إلقاؤه إذا لم يتطابق النمط مع نوع برنامج التشغيل. |

### انظر أيضًا

* class [Feature](../../feature/)
* interface [IFeatureStyle](../../ifeaturestyle/)
* class [VectorLayer](../)
* namespace [Aspose.Gis](../../vectorlayer/)
* assembly [Aspose.GIS](../../../)



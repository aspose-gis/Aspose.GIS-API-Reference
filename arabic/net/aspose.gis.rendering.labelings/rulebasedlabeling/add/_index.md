---
title: "RuleBasedLabeling.Add"
second_title: "مرجع API لـ Aspose.GIS لـ .NET"
description: "طريقة RuleBasedLabeling. تضيف LabelingRule جديدة"
type: docs
weight: 40
url: /ar/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

يضيف جديدًا [`LabelingRule`](../../labelingrule/).

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| تصفية | Func`2 | يحدد متى يجب تطبيق التسمية على عنصر. |
| التسمية | التسمية | التسمية لتطبيقها على عنصر عندما *filter* يُعيد true. |

### انظر أيضًا

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

يضيف قاعدة.

```csharp
public void Add(LabelingRule rule)
```

| معامل | نوع | الوصف |
| --- | --- | --- |
| قاعدة | LabelingRule | قاعدة للإضافة. |

### الاستثناءات

| استثناء | شرط |
| --- | --- |
| ArgumentNullException | الوسيط هو `null`. |

### انظر أيضًا

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)



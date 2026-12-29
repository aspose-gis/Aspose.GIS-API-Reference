---
title: "RuleBasedLabeling.Add"
second_title: "Referensi API Aspose.GIS untuk .NET"
description: "Metode RuleBasedLabeling. Menambahkan LabelingRule baru"
type: docs
weight: 40
url: /id/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

Menambahkan [`LabelingRule`](../../labelingrule/) baru.

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| filter | Func`2 | Menentukan kapan pelabelan harus diterapkan pada sebuah fitur. |
| labeling | Labeling | Pelabelan yang diterapkan pada sebuah fitur ketika *filter* mengembalikan true. |

### Lihat Juga

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

Menambahkan sebuah aturan.

```csharp
public void Add(LabelingRule rule)
```

| Parameter | Tipe | Deskripsi |
| --- | --- | --- |
| aturan | LabelingRule | Aturan untuk ditambahkan. |

### Pengecualian

| pengecualian | kondisi |
| --- | --- |
| ArgumentNullException | Argumen adalah `null`. |

### Lihat Juga

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)



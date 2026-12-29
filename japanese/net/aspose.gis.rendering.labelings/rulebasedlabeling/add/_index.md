---
title: "RuleBasedLabeling.Add"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "RuleBasedLabeling メソッド。 新しい LabelingRule を追加します。"
type: docs
weight: 40
url: /ja/net/aspose.gis.rendering.labelings/rulebasedlabeling/add/
---
## Add(Func&lt;Feature, bool&gt;, Labeling) {#add_1}

新しい [`LabelingRule`](../../labelingrule/) を追加します。

```csharp
public void Add(Func<Feature, bool> filter, Labeling labeling)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| フィルタ | Func`2 | ラベリングをフィーチャーに適用すべきタイミングを決定します。 |
| ラベリング | ラベリング | *filter* が true を返すときにフィーチャーに適用するラベリング。 |

### 関連項目

* class [Feature](../../../aspose.gis/feature/)
* class [Labeling](../../labeling/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)

---

## Add(LabelingRule) {#add}

ルールを追加します。

```csharp
public void Add(LabelingRule rule)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ルール | LabelingRule | 追加するルール。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |

### 関連項目

* class [LabelingRule](../../labelingrule/)
* class [RuleBasedLabeling](../)
* namespace [Aspose.Gis.Rendering.Labelings](../../rulebasedlabeling/)
* assembly [Aspose.GIS](../../../)



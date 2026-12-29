---
title: "RuleBasedSymbolizer.Add"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "RuleBasedSymbolizer メソッド。新しい Rule を追加します"
type: docs
weight: 40
url: /ja/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/
---
## Add(Func&lt;Feature, bool&gt;, VectorSymbolizer) {#add_1}

新しい [`Rule`](../../rule/) を追加します。

```csharp
public void Add(Func<Feature, bool> filter, VectorSymbolizer symbolizer)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| フィルタ | Func`2 | シンボライザーをフィーチャに適用すべきタイミングを決定します。 |
| symbolizer | VectorSymbolizer | *filter* が true を返すときにフィーチャに適用するシンボライザーです。 |

### 関連項目

* class [Feature](../../../aspose.gis/feature/)
* class [VectorSymbolizer](../../vectorsymbolizer/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)

---

## Add(Rule) {#add}

ルールを追加します。

```csharp
public void Add(Rule rule)
```

| パラメーター | 型 | 説明 |
| --- | --- | --- |
| ルール | Rule | 追加するルール。 |

### 例外

| 例外 | 条件 |
| --- | --- |
| ArgumentNullException | 引数は `null` です。 |

### 関連項目

* class [Rule](../../rule/)
* class [RuleBasedSymbolizer](../)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../rulebasedsymbolizer/)
* assembly [Aspose.GIS](../../../)



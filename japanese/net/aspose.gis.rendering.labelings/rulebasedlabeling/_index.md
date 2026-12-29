---
title: "クラス RuleBasedLabeling"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Rendering.Labelings.RuleBasedLabeling クラス。ユーザー定義ルールに従ってフィーチャにラベリングを適用します。"
type: docs
weight: 4140
url: /ja/net/aspose.gis.rendering.labelings/rulebasedlabeling/
---
## RuleBasedLabeling class

ユーザー定義ルールに従ってフィーチャーにラベリングを適用します。

```csharp
public class RuleBasedLabeling : Labeling, IReadOnlyList<LabelingRule>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [RuleBasedLabeling](rulebasedlabeling/)() | デフォルトコンストラクタです。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Count](../../aspose.gis.rendering.labelings/rulebasedlabeling/count/) { get; } | ルールの数を取得します。 |
| [Item](../../aspose.gis.rendering.labelings/rulebasedlabeling/item/) { get; } | 指定されたインデックスのルールを取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add)(LabelingRule) | ルールを追加します。 |
| [Add](../../aspose.gis.rendering.labelings/rulebasedlabeling/add/#add_1)(Func&lt;Feature, bool&gt;, Labeling) | 新しい[`LabelingRule`](../labelingrule/)を追加します。 |
| [AddElseRule](../../aspose.gis.rendering.labelings/rulebasedlabeling/addelserule/)(Labeling) | フィルタリングルールに一致しないフィーチャに適用されるラベリングを追加します。 |
| [GetEnumerator](../../aspose.gis.rendering.labelings/rulebasedlabeling/getenumerator/)() | ルールを反復処理する列挙子を返します。 |

### 関連項目

* class [Labeling](../labeling/)
* class [LabelingRule](../labelingrule/)
* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)



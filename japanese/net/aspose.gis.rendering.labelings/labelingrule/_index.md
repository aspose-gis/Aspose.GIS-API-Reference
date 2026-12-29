---
title: "クラス LabelingRule"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Rendering.Labelings.LabelingRule クラス。RuleBasedLabeling 用のユーザー定義ルールです。"
type: docs
weight: 4080
url: /ja/net/aspose.gis.rendering.labelings/labelingrule/
---
## LabelingRule class

[`RuleBasedLabeling`](../rulebasedlabeling/) 用のユーザー定義ルールです。

```csharp
public class LabelingRule
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Filter](../../aspose.gis.rendering.labelings/labelingrule/filter/) { get; } | "filter-rule" がフィーチャにラベリングを適用すべきかを判断します。`true` を返す場合はラベリングが使用され、そうでない場合はフィーチャがスキップされます。 |
| [IsElseRule](../../aspose.gis.rendering.labelings/labelingrule/iselserule/) { get; } | このルールが "else-rule" かどうかを示す値を取得します。 |
| [IsFilterRule](../../aspose.gis.rendering.labelings/labelingrule/isfilterrule/) { get; } | このルールが "filter-rule" かどうかを示す値を取得します。 |
| [Labeling](../../aspose.gis.rendering.labelings/labelingrule/labeling/) { get; } | フィーチャに適用するラベリング。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.labelings/labelingrule/createelserule/)(Labeling) | フィーチャがいずれのフィルタールールにも一致しない場合にラベリングを適用する新しいルールを作成します。 |
| static [CreateFilterRule](../../aspose.gis.rendering.labelings/labelingrule/createfilterrule/)(Func&lt;Feature, bool&gt;, Labeling) | フィーチャがフィルターを通過したときにラベリングを適用する新しいルールを作成します。 |

### 関連項目

* namespace [Aspose.Gis.Rendering.Labelings](../../aspose.gis.rendering.labelings/)
* assembly [Aspose.GIS](../../)



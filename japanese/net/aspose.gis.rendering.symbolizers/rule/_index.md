---
title: "クラス Rule"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Rendering.Symbolizers.Rule クラス。RuleBasedSymbolizer 用のユーザー定義ルールです"
type: docs
weight: 4370
url: /ja/net/aspose.gis.rendering.symbolizers/rule/
---
## Rule class

[`RuleBasedSymbolizer`](../rulebasedsymbolizer/) 用のユーザー定義ルールです。

```csharp
public class Rule
```

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Filter](../../aspose.gis.rendering.symbolizers/rule/filter/) { get; } | \"filter-rule\" がフィーチャにシンボライザーを適用すべきかを判断します。`true` を返す場合はシンボライザーが使用され、そうでない場合はフィーチャがスキップされます。 |
| [IsElseRule](../../aspose.gis.rendering.symbolizers/rule/iselserule/) { get; } | このルールが "else-rule" かどうかを示す値を取得します。 |
| [IsFilterRule](../../aspose.gis.rendering.symbolizers/rule/isfilterrule/) { get; } | このルールが "filter-rule" かどうかを示す値を取得します。 |
| [Symbolizer](../../aspose.gis.rendering.symbolizers/rule/symbolizer/) { get; } | フィーチャに適用するシンボライザー。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| static [CreateElseRule](../../aspose.gis.rendering.symbolizers/rule/createelserule/)(VectorSymbolizer) | フィルタールールに一致しない場合にシンボライザーをフィーチャに適用する新しいルールを作成します。 |
| static [CreateFilterRule](../../aspose.gis.rendering.symbolizers/rule/createfilterrule/)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | フィルターを通過したときにシンボライザーをフィーチャに適用する新しいルールを作成します。 |

### 関連項目

* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)



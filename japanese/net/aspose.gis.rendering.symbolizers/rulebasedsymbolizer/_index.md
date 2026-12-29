---
title: "クラス RuleBasedSymbolizer"
second_title: "Aspose.GIS for .NET API リファレンス"
description: "Aspose.Gis.Rendering.Symbolizers.RuleBasedSymbolizer クラス。ユーザー定義のルールに従ってシンボライザーをフィーチャジオメトリに適用します"
type: docs
weight: 4380
url: /ja/net/aspose.gis.rendering.symbolizers/rulebasedsymbolizer/
---
## RuleBasedSymbolizer class

ユーザー定義のルールに従って、シンボライザーをフィーチャジオメトリに適用します。

```csharp
public class RuleBasedSymbolizer : VectorSymbolizer, IReadOnlyList<Rule>
```

## コンストラクタ

| 名前 | 説明 |
| --- | --- |
| [RuleBasedSymbolizer](rulebasedsymbolizer/)() | デフォルトコンストラクタです。 |

## プロパティ

| 名前 | 説明 |
| --- | --- |
| [Count](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/count/) { get; } | ルールの数を取得します。 |
| [Item](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/item/) { get; } | 指定されたインデックスのルールを取得します。 |

## メソッド

| 名前 | 説明 |
| --- | --- |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add)(Rule) | ルールを追加します。 |
| [Add](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/add/#add_1)(Func&lt;Feature, bool&gt;, VectorSymbolizer) | 新しい[`Rule`](../rule/) を追加します。 |
| [AddElseRule](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/addelserule/)(VectorSymbolizer) | フィルタリングルールに一致しないフィーチャに適用されるシンボライザーを追加します。 |
| [GetEnumerator](../../aspose.gis.rendering.symbolizers/rulebasedsymbolizer/getenumerator/)() | ルールを反復処理する列挙子を返します。 |

### 関連項目

* class [VectorSymbolizer](../vectorsymbolizer/)
* class [Rule](../rule/)
* namespace [Aspose.Gis.Rendering.Symbolizers](../../aspose.gis.rendering.symbolizers/)
* assembly [Aspose.GIS](../../)


